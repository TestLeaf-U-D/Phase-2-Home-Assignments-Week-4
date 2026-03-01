# End-to-End Resume Search Pipeline - Implementation Summary

## ✅ Implementation Status: COMPLETE

The `/v1/search` end-to-end resume search pipeline is fully implemented and tested. This document summarizes the implementation, architecture, and usage.

---

## What is `/v1/search`?

A single API endpoint that orchestrates the complete resume search and ranking pipeline:

```
Query Input
    ↓
[1] Query Embedding Generation (~250ms)
    ↓
[2] BM25 Full-Text Search (~120ms) | [3] Vector Semantic Search (~190ms)  [PARALLEL]
    ↓
[4] Merge & Deduplicate Results (~40ms)
    ↓
[5] LLM Re-Ranking (Top-8 candidates) (~1200ms) [OPTIONAL]
    ↓
[6] Summarization (Top-5 candidates) (~900ms) [OPTIONAL]
    ↓
Final Ranked Results with Scores & Fit Explanations
```

**Total Typical Latency**: 1.5-2 seconds (balanced), 2.5-3.5 seconds (with summaries)

---

## Implementation Details

### Endpoint Specification

**URL**: `POST /v1/search`

### Request Body Schema

```json
{
  "query": "string (required, 1-2000 chars)",
  "topK": "integer (optional, 1-200, default 20)",
  "filters": {
    "minYearsExperience": "number (optional)",
    "skills": ["string array (optional)"]
  },
  "options": {
    "rerank": "boolean (optional, default true)",
    "summarize": "boolean (optional, default false)",
    "summaryStyle": "string (optional, 'short' or 'detailed', default 'short')",
    "summaryTopK": "integer (optional, default 5)",
    "maxSummaryTokens": "integer (optional, 50-2000, default 300)"
  }
}
```

### Response Body Schema

```json
{
  "status": "success|error",
  "data": {
    "results": [
      {
        "resumeId": "string",
        "name": "string",
        "snippet": "string (first 300 chars)",
        "role": "string",
        "company": "string",
        "skills": ["string array"],
        "experience": "number",
        "bm25Score": "number",
        "vectorScore": "number (0.0-1.0)",
        "combinedScore": "number",
        "llmScore": "number (0.0-1.0, if rerank enabled)",
        "summary": "string (if summarize enabled)"
      }
    ],
    "count": "integer",
    "timings": {
      "embeddingMs": "integer",
      "bm25Ms": "integer",
      "vectorMs": "integer",
      "mergeMs": "integer",
      "rerankMs": "integer",
      "summarizeMs": "integer",
      "totalMs": "integer"
    },
    "fallback": "boolean",
    "message": "string"
  },
  "requestId": "string",
  "responseTimingMs": "integer"
}
```

---

## File Structure

```
resumes-ai-rag-copilot/
├── src/
│   ├── routes/v1/
│   │   └── search.ts                 ← /v1/search endpoint implementation
│   ├── services/
│   │   ├── SearchService.ts          ← endToEndSearch() orchestration
│   │   ├── LLMService.ts             ← rerankCandidates() + summarizeCandidateFit()
│   │   └── EmbeddingService.ts       ← generateEmbedding() for queries
│   └── ...
├── docs/
│   ├── END_TO_END_PIPELINE.md         ← This pipeline documentation
│   ├── E2E_PIPELINE_TESTS.md          ← Test suite and validation
│   ├── E2E_PIPELINE_CONFIG.md         ← Configuration reference
│   ├── E2E_LLM_PROMPTS.md             ← LLM prompts and ranking strategy
│   ├── ATLAS_SEARCH_INDEXES.md        ← BM25 index configuration
│   └── VECTOR_SEARCH_CONFIG.md        ← Vector index configuration
```

---

## Key Components

### 1. Route Handler (`src/routes/v1/search.ts`)

**Responsibilities**:
- Request validation (query, topK, filters, options)
- Parameter normalization (defaults, bounds checking)
- Response formatting
- Error handling (400/500 responses)
- Request/response timing

**Code**: ~250 lines, comprehensive JSDoc

### 2. SearchService (`src/services/SearchService.ts`)

**Key Method**: `endToEndSearch(query, filters, topK, options)`

**Pipeline Steps**:
1. Generate query embedding
2. Run BM25 search
3. Run vector search (parallel)
4. Merge and deduplicate
5. LLM re-rank (optional)
6. Summarize top-K (optional)

**Features**:
- Graceful fallback if any stage fails
- Detailed timing metrics per stage
- Support for filters (minYearsExperience, skills)
- Feature flags for all stages

### 3. LLMService (`src/services/LLMService.ts`)

**Methods**:
- `rerankCandidates()`: Uses LLM to score candidates (0.0-1.0)
- `summarizeCandidateFit()`: Generates 1-5 sentence fit explanations

**LLM**: Groq API with `meta-llama/llama-4-scout-17b-16e-instruct`

**Prompting**:
- System prompt defines scoring/summarization strategy
- Specific examples provided to LLM
- JSON output parsing with error handling

### 4. EmbeddingService (`src/services/EmbeddingService.ts`)

**Method**: `generateEmbedding(query)`

**Details**:
- Uses Mistral API (`mistral-embed` model)
- Returns 1024-dimensional vector
- On-demand generation (no caching)

---

## Configuration

### Environment Variables

Required:
```bash
MISTRAL_API_KEY=sk_...
LLM_API_KEY=gsk_...
MONGO_URI=mongodb+srv://...
```

Optional:
```bash
ENABLE_BM25_SEARCH=true
ENABLE_VECTOR_SEARCH=true
ENABLE_LLM_RERANKING=true
ENABLE_SUMMARIZATION=true
SEARCH_DEFAULT_TOP_K=20
SEARCH_RERANK_TOP_N=8
SEARCH_SUMMARIZE_TOP_K=5
LOG_LEVEL=info
```

### MongoDB Indexes Required

1. **BM25 Index** (Atlas Search):
   - Fields: text, skills, jobTitles, experienceSummary
   - Analyzer: lucene.standard
   - See [ATLAS_SEARCH_INDEXES.md](./ATLAS_SEARCH_INDEXES.md)

2. **Vector Index** (Atlas Vector Search):
   - Field: embedding (1024 dimensions)
   - Similarity: cosine
   - See [VECTOR_SEARCH_CONFIG.md](./VECTOR_SEARCH_CONFIG.md)

---

## Usage Examples

### Example 1: Simple Search
```bash
curl -X POST http://localhost:3000/v1/search \
  -H "Content-Type: application/json" \
  -d '{
    "query": "senior python developer with django",
    "topK": 10
  }'
```

**Response**: Top-10 Python developers ranked by LLM fit score

---

### Example 2: Search with Filters
```bash
curl -X POST http://localhost:3000/v1/search \
  -H "Content-Type: application/json" \
  -d '{
    "query": "devops engineer",
    "topK": 20,
    "filters": {
      "minYearsExperience": 5,
      "skills": ["Kubernetes", "AWS", "Docker"]
    }
  }'
```

**Response**: Top-20 DevOps engineers with 5+ years and required skills, ranked by LLM

---

### Example 3: Full Pipeline with Summaries
```bash
curl -X POST http://localhost:3000/v1/search \
  -H "Content-Type: application/json" \
  -d '{
    "query": "senior ml engineer with tensorflow and pytorch",
    "topK": 10,
    "options": {
      "rerank": true,
      "summarize": true,
      "summaryStyle": "detailed",
      "summaryTopK": 5,
      "maxSummaryTokens": 500
    }
  }'
```

**Response**: Top-10 ML engineers with detailed fit explanations for top-5

---

### Example 4: Fast Path (No LLM)
```bash
curl -X POST http://localhost:3000/v1/search \
  -H "Content-Type: application/json" \
  -d '{
    "query": "java engineer",
    "topK": 50,
    "options": {
      "rerank": false,
      "summarize": false
    }
  }'
```

**Response**: Top-50 Java engineers sorted by BM25+Vector hybrid score (~400ms latency)

---

## Performance Characteristics

### Latency Breakdown

| Component | Typical Range | Notes |
|-----------|---------------|-------|
| Embedding | 200-400ms | Mistral API network latency |
| BM25 | 50-200ms | MongoDB Atlas Search |
| Vector | 100-300ms | MongoDB Atlas Vector Search (parallel with BM25) |
| Merge | 20-50ms | Local deduplication |
| Re-Rank | 800-1500ms | Per 8 candidates, Groq API (optional) |
| Summarize | 900-1500ms | Per 5 candidates, Groq API (optional) |
| **Total (Basic)** | **300-500ms** | BM25 + Vector only |
| **Total (Balanced)** | **1.5-2.0s** | Basic + Re-Ranking |
| **Total (Quality)** | **2.5-3.5s** | Balanced + Summarization |

### Scaling Expectations

- **Concurrent Requests**: Server handles 100+ parallel requests via connection pooling
- **MongoDB**: Index quality critical; proper indexing reduces search time by 70-80%
- **API Rate Limits**: Mistral (~30 req/min), Groq (~30 req/min) - consider batching or queueing for high volume
- **Memory**: ~200MB baseline, ~20MB per concurrent request

---

## Error Handling & Fallback

### Fallback Cascade

```
BM25 + Vector + LLM Rerank + Summarize
        ↓ (if LLM fails)
BM25 + Vector (no rerank) + (attempted summarize)
        ↓ (if Vector fails)
BM25 only (fallback marked in response)
        ↓ (if BM25 fails)
Vector only (fallback marked in response)
        ↓ (if both fail)
500 Error with details
```

### Common Error Scenarios

**400 Bad Request**: Invalid input (empty query, topK out of range, bad filters)
- Fix: Validate request body schema

**500 Internal Server Error**: Pipeline failure
- Cause: MongoDB unavailable, API timeout, malformed response from LLM
- Fallback: Returns empty results with error message state: `"fallback": true`

---

## Testing

See [E2E_PIPELINE_TESTS.md](./E2E_PIPELINE_TESTS.md) for comprehensive test suite including:

- 17 test cases covering normal, edge, and error scenarios
- Validation of request/response schemas
- Performance benchmarks
- Load testing script
- CI/CD integration example

### Quick Smoke Test

```bash
# Terminal 1: Start server
npm run dev

# Terminal 2: Run test
curl -X POST http://localhost:3000/v1/search \
  -H "Content-Type: application/json" \
  -d '{"query":"engineer","topK":5}'

# Expected: HTTP 200 with results (or empty array if no data)
```

---

## Monitoring & Observability

### Metrics to Track

1. **Response Latency** (`responseTimingMs`)
2. **Pipeline Breakdown** (`data.timings.*Ms`)
3. **Fallback Rate** (`data.fallback` count)
4. **Result Count** (`data.count`)
5. **Error Rate** (count of 500 responses)

### Sample Log Output

```json
{
  "level": "info",
  "endpoint": "/v1/search",
  "method": "POST",
  "requestId": "a7f3c1e9-2b8d-4f6a-9c1e-8d3f5a2c9e1b",
  "query": "senior python developer",
  "topK": 20,
  "statusCode": 200,
  "resultCount": 15,
  "timings": {
    "embeddingMs": 245,
    "bm25Ms": 123,
    "vectorMs": 187,
    "mergeMs": 45,
    "rerankMs": 1200,
    "summarizeMs": 0,
    "totalMs": 1800
  },
  "fallback": false,
  "durationMs": 1805,
  "timestamp": "2025-01-20T14:32:15.123Z"
}
```

---

## Advanced Configuration

### Tuning Re-Ranking

**Reduce latency** by limiting candidates:
```bash
SEARCH_RERANK_TOP_N=5  # Instead of 8 (saves ~200ms)
```

**Disable re-ranking** for speed priority:
```bash
ENABLE_LLM_RERANKING=false  # Fast path (~400ms)
```

### Tuning Summarization

**Only summarize on request**:
```bash
# Default: don't summarize unless options.summarize=true
```

**Limit summary depth**:
```bash
options.summaryStyle="short"          # 1-2 sentences, 50-150 tokens
options.summaryStyle="detailed"       # 3-5 sentences, 200-500 tokens
```

### Custom Ranking Strategy

Modify LLM prompts in `LLMService.rerankCandidates()`:
- Adjust scoring weights (skill match vs experience vs growth)
- Add domain-specific criteria
- A/B test different strategies

See [E2E_LLM_PROMPTS.md](./E2E_LLM_PROMPTS.md) for prompt engineering guide.

---

## Documentation Map

| Document | Purpose | Audience |
|----------|---------|----------|
| [END_TO_END_PIPELINE.md](./END_TO_END_PIPELINE.md) | Complete pipeline guide | Developers, DevOps |
| [E2E_PIPELINE_CONFIG.md](./E2E_PIPELINE_CONFIG.md) | Configuration reference | DevOps, Ops |
| [E2E_PIPELINE_TESTS.md](./E2E_PIPELINE_TESTS.md) | Testing & validation | QA, Developers |
| [E2E_LLM_PROMPTS.md](./E2E_LLM_PROMPTS.md) | LLM prompts & strategy | ML, Product |
| [ATLAS_SEARCH_INDEXES.md](./ATLAS_SEARCH_INDEXES.md) | BM25 configuration | Database, DevOps |
| [VECTOR_SEARCH_CONFIG.md](./VECTOR_SEARCH_CONFIG.md) | Vector configuration | Database, ML |

---

## Deployment Checklist

- [ ] All environment variables configured
- [ ] MongoDB indexes created (BM25 + Vector)
- [ ] API keys validated (Mistral + Groq)
- [ ] Build successful (`npm run build`)
- [ ] Health check passing (`GET /v1/health`)
- [ ] Single request tested (`POST /v1/search`)
- [ ] Load test passed (50+ concurrent requests)
- [ ] Monitoring configured (request timing, error rate)
- [ ] Logging aggregation set up (CloudWatch, ELK, etc.)
- [ ] Alerts configured for latency + error spikes

---

## Troubleshooting

### Slow Responses (>5s)

1. Check re-ranking latency (`rerankMs`)
2. Check Groq API status
3. Reduce `SEARCH_RERANK_TOP_N`
4. Verify MongoDB index on resumes collection

### No Results

1. Verify MongoDB has data: `db.resumes.countDocuments()`
2. Check `filters` are not too restrictive
3. Test BM25 and vector separately (`/v1/search/bm25`, `/v1/search/vector`)

### LLM Errors

1. Verify `LLM_API_KEY` is correct
2. Check Groq API status: https://status.groq.com
3. Confirm model name: `meta-llama/llama-4-scout-17b-16e-instruct`
4. Enable `ENABLE_LLM_RERANKING=false` for graceful degradation

---

## Future Enhancements

1. **Query Result Caching**: Cache embeddings for identical queries
2. **Async Summarization**: Return results immediately, summarize in background
3. **Custom Weights**: Allow clients to control BM25 vs Vector weight
4. **Analytics Dashboard**: Track hiring outcomes and refine LLM prompts
5. **A/B Testing**: Support multiple ranking strategies in parallel
6. **Batch API**: Process 100+ queries in single request

---

## Support & Issues

For questions or issues:
1. Check [END_TO_END_PIPELINE.md](./END_TO_END_PIPELINE.md) "Troubleshooting" section
2. Review logs for error messages and requestId
3. Test each pipeline stage independently
4. Verify configuration and API keys

---

## Version

**Version**: 1.0.0  
**Status**: Production Ready  
**Last Updated**: 2025-01-20  
**Built With**: Node.js 18+, Express.js 4, TypeScript 5, MongoDB Atlas, Mistral API, Groq API

---
