# End-to-End Resume Search Pipeline - Documentation

Welcome! This folder contains complete documentation for the `/v1/search` end-to-end resume search pipeline.

## 📋 Quick Navigation

### For First-Time Users

Start here if you're new to the system:

1. **[E2E_IMPLEMENTATION_SUMMARY.md](./E2E_IMPLEMENTATION_SUMMARY.md)** ← **START HERE**
   - What is the `/v1/search` endpoint?
   - Quick examples and usage
   - Performance characteristics
   - 10-minute read

### For Developers

Ready to use the endpoint in code:

1. **[END_TO_END_PIPELINE.md](./END_TO_END_PIPELINE.md)**
   - Detailed API specification (request/response schemas)
   - 6-stage pipeline architecture
   - Complete configuration reference
   - Error handling and fallback logic
   - Advanced tuning options
   - ~30-minute read

2. **[E2E_LLM_PROMPTS.md](./E2E_LLM_PROMPTS.md)**
   - How LLM re-ranking works
   - How summarization works
   - Prompt engineering best practices
   - Custom ranking strategies
   - ~20-minute read for prompt customization

### For DevOps & Operations

Setting up and running the system:

1. **[E2E_PIPELINE_CONFIG.md](./E2E_PIPELINE_CONFIG.md)**
   - Environment variables reference
   - Quick start guide
   - Configuration profiles (dev/test/prod)
   - API key setup
   - Troubleshooting guide
   - ~15-minute read

2. **[ATLAS_SEARCH_INDEXES.md](./ATLAS_SEARCH_INDEXES.md)**
   - BM25 search index setup
   - Full-text search configuration
   - MongoDB Atlas UI instructions
   - Sample queries

3. **[VECTOR_SEARCH_CONFIG.md](./VECTOR_SEARCH_CONFIG.md)**
   - Vector search index setup
   - ANN (approximate nearest neighbor) configuration
   - Similarity scoring explanation
   - Performance tuning

### For QA & Testing

Testing and validation:

1. **[E2E_PIPELINE_TESTS.md](./E2E_PIPELINE_TESTS.md)**
   - 17 comprehensive test cases
   - Performance benchmarks
   - Load testing scripts
   - CI/CD integration example
   - ~40-minute comprehensive test suite

### For Product & Analytics

Understanding ranking and performance:

1. **[E2E_LLM_PROMPTS.md](./E2E_LLM_PROMPTS.md)** → "Advanced: Custom Ranking Strategies" section
   - How to customize ranking for different hiring scenarios
   - Monitoring ranking quality
   - A/B testing different strategies

---

## 📊 Document Relationships

```
┌─────────────────────────────────────────┐
│  E2E_IMPLEMENTATION_SUMMARY             │ ← START HERE
│  (High-level overview, quick examples)  │
└─────────────────┬───────────────────────┘
                  │
        ┌─────────┴──────────┬─────────────┐
        ▼                    ▼             ▼
  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
  │ END_TO_END_  │  │ E2E_PIPELINE │  │ E2E_LLM_     │
  │ PIPELINE     │  │ CONFIG       │  │ PROMPTS      │
  │ (Technical)  │  │ (Operations) │  │ (Ranking)    │
  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘
         │                 │                 │
    ┌────┴─────┐      ┌────┴─────┐     ┌────┴──────┐
    ▼          ▼      ▼          ▼     ▼           ▼
  ATLAS_    VECTOR_  E2E_PIPELINE   (Prompt
  SEARCH_   SEARCH_  TESTS        Examples)
  INDEXES   CONFIG
```

---

## 🚀 Quick Start (5 Minutes)

### 1. Read This First
```bash
# Read the summary to understand what /v1/search does
open E2E_IMPLEMENTATION_SUMMARY.md
```

### 2. Try It Out
```bash
# Start server
npm run dev

# Test endpoint (from another terminal)
curl -X POST http://localhost:3000/v1/search \
  -H "Content-Type: application/json" \
  -d '{"query":"senior engineer","topK":5}'
```

### 3. If It Works ✓
```bash
# Explore examples in E2E_IMPLEMENTATION_SUMMARY.md
# Then read E2E_PIPELINE.md for full API spec
```

### 4. If It Doesn't Work ✗
```bash
# Check E2E_PIPELINE_CONFIG.md "Troubleshooting" section
# Verify environment variables and API keys
```

---

## 📚 Document Summaries

### E2E_IMPLEMENTATION_SUMMARY.md
**What**: High-level overview  
**Length**: ~15 min read  
**Best For**: Everyone (start here)  
**Contains**:
- What is `/v1/search`?
- Basic examples
- File structure
- Performance characteristics
- Deployment checklist

### END_TO_END_PIPELINE.md
**What**: Complete technical specification  
**Length**: ~45 min read  
**Best For**: Developers, architects  
**Contains**:
- Detailed API specification
- 6-stage pipeline architecture
- Stage-by-stage explanations
- All configuration options
- Performance tuning
- Monitoring

### E2E_PIPELINE_CONFIG.md
**What**: Configuration and deployment  
**Length**: ~20 min read  
**Best For**: DevOps, system administrators  
**Contains**:
- Environment variables
- Quick start guide
- Configuration profiles
- API key setup
- Troubleshooting

### E2E_LLM_PROMPTS.md
**What**: LLM ranking and summarization  
**Length**: ~30 min read  
**Best For**: ML engineers, product managers  
**Contains**:
- Re-ranking prompts and strategy
- Summarization prompts
- Prompt engineering best practices
- Custom ranking strategies
- Continuous improvement

### E2E_PIPELINE_TESTS.md
**What**: Testing and validation  
**Length**: ~45 min comprehensive  
**Best For**: QA engineers, testers  
**Contains**:
- 17 test cases with expected responses
- Performance benchmarks
- Load testing script
- Manual testing checklist
- CI/CD integration

### ATLAS_SEARCH_INDEXES.md
**What**: BM25 full-text search configuration  
**Length**: ~15 min read  
**Best For**: Database engineers, DevOps  
**Contains**:
- BM25 index JSON configuration
- MongoDB Atlas UI instructions
- Sample queries
- Troubleshooting

### VECTOR_SEARCH_CONFIG.md
**What**: Vector ANN search configuration  
**Length**: ~20 min read  
**Best For**: Database engineers, ML engineers  
**Contains**:
- Vector index JSON configuration
- $vectorSearch aggregation operator
- Similarity scoring explanation
- Performance tuning details

---

## 🔄 Common Workflows

### Scenario 1: "I want to use the search API"
```
1. Read: E2E_IMPLEMENTATION_SUMMARY.md
2. Read: END_TO_END_PIPELINE.md (API Specification section)
3. Code: Use examples from E2E_IMPLEMENTATION_SUMMARY.md
4. Test: Copy curl examples and try them out
```

### Scenario 2: "I want to deploy this to production"
```
1. Read: E2E_IMPLEMENTATION_SUMMARY.md (Deployment Checklist)
2. Read: E2E_PIPELINE_CONFIG.md (all sections)
3. Read: ATLAS_SEARCH_INDEXES.md
4. Read: VECTOR_SEARCH_CONFIG.md
5. Setup: MongoDB indexes, environment variables, API keys
6. Deploy: Use Docker/Kubernetes guidance
7. Test: Run E2E_PIPELINE_TESTS.md test suite
```

### Scenario 3: "I want to improve search quality"
```
1. Read: END_TO_END_PIPELINE.md (How Results Are Ranked)
2. Read: E2E_LLM_PROMPTS.md (entire document)
3. Customize: Modify LLM prompts in LLMService
4. Test: A/B test different ranking strategies
5. Monitor: Track hiring outcomes and refine
```

### Scenario 4: "I want to make search faster"
```
1. Read: END_TO_END_PIPELINE.md (Performance Characteristics)
2. Read: E2E_PIPELINE_CONFIG.md (Performance Tuning)
3. Suggest Options:
   - Disable re-ranking (10× faster)
   - Disable summarization (fast by default)
   - Reduce re-rank candidates (SEARCH_RERANK_TOP_N)
   - Use fast path (BM25 only, no vector)
```

### Scenario 5: "Something is broken"
```
1. Check: E2E_PIPELINE_CONFIG.md (Troubleshooting section)
2. Check: END_TO_END_PIPELINE.md (Error Handling & Fallback)
3. Check: Logs with requestId to trace the issue
4. Test: Each pipeline stage separately (/v1/search/bm25, /v1/search/vector)
5. Verify: API keys, MongoDB connection, indexes
```

---

## 📖 Reading Order by Role

### Backend Developer
```
1. E2E_IMPLEMENTATION_SUMMARY.md (15 min)
2. END_TO_END_PIPELINE.md (45 min)
3. E2E_LLM_PROMPTS.md sections: Re-Ranking, Summarization (20 min)
Total: ~80 minutes to understand fully
```

### DevOps Engineer
```
1. E2E_IMPLEMENTATION_SUMMARY.md (15 min)
2. E2E_PIPELINE_CONFIG.md (20 min)
3. ATLAS_SEARCH_INDEXES.md (15 min)
4. VECTOR_SEARCH_CONFIG.md (10 min)
Total: ~60 minutes to be ready for deployment
```

### QA Engineer
```
1. E2E_IMPLEMENTATION_SUMMARY.md (15 min)
2. E2E_PIPELINE_TESTS.md (45 min)
3. END_TO_END_PIPELINE.md (Performance section) (10 min)
Total: ~70 minutes to run comprehensive tests
```

### ML Engineer / Product Manager
```
1. E2E_IMPLEMENTATION_SUMMARY.md (15 min)
2. E2E_LLM_PROMPTS.md (30 min)
3. END_TO_END_PIPELINE.md (Error Handling section) (10 min)
Total: ~55 minutes to understand ranking strategy
```

---

## 🎯 Key Concepts

### The 6-Stage Pipeline

1. **Embedding**: Query → 1024-dim vector (Mistral API)
2. **BM25 Search**: Keyword matching across resume text
3. **Vector Search**: Semantic matching via ANN
4. **Merge**: Combine results, deduplicate
5. **Re-Rank**: LLM scores candidates (0-1.0)
6. **Summarize**: LLM generates fit explanations

### Response Timings

- **Embedding**: 200-400ms (external API)
- **BM25+Vector**: 150-300ms combined (parallel execution)
- **Merge**: 20-50ms (local)
- **Re-Rank**: 800-1500ms (external LLM API)
- **Summarize**: 900-1500ms for 5 candidates (external LLM API)
- **Total**: 1.5s (fast path) to 3.5s (full quality)

### Configuration Profiles

- **Development**: LLM re-ranking disabled for speed
- **Testing**: Full pipeline enabled
- **Production**: Balanced (re-rank enabled, summarize off by default)

---

## 🔗 Related Files

**Main Codebase**:
- `src/routes/v1/search.ts` - Endpoint implementation
- `src/services/SearchService.ts` - Pipeline orchestration
- `src/services/LLMService.ts` - Re-ranking + summarization
- `src/services/EmbeddingService.ts` - Query embeddings

**Configuration**:
- `.env.example` - Environment variable template
- `src/config/index.ts` - Code-level configuration

**Testing**:
- `tests/` - Unit and integration tests

---

## 💡 Tips & Tricks

1. **For Development**: Disable LLM re-ranking to get instant feedback
   ```bash
   ENABLE_LLM_RERANKING=false
   ```

2. **For Debugging**: Use `requestId` in logs to trace pipeline stages
   ```
   [requestId] Embedding: 250ms
   [requestId] BM25: 130ms
   [requestId] Vector: 190ms
   [requestId] Merge: 40ms
   [requestId] Rerank: 1200ms
   [requestId] Total: 1810ms
   ```

3. **For Performance**: Use fast path when LLM quality not needed
   ```bash
   # Just keyword search (10× faster)
   POST /v1/search with options.rerank=false, summarize=false
   ```

4. **For Quality**: Enable summaries for hiring managers
   ```bash
   # Full quality with explanations
   POST /v1/search with summarize=true
   ```

---

## ❓ FAQ

**Q: What's the difference between BM25 and Vector search?**
A: BM25 matches keywords (good for specific tech names), Vector matches meaning (good for fuzzy concepts). Best: use both.

**Q: Why is LLM re-ranking needed?**
A: LLM understands context better than algorithms. "5 years React" + "full-stack" together = better fit than just keyword matching.

**Q: Can I disable re-ranking or summarization?**
A: Yes! Both are optional. Disable for speed, enable for quality.

**Q: What if MongoDB doesn't have vector embeddings yet?**
A: Disable ENABLE_VECTOR_SEARCH=false. System falls back to BM25 only.

**Q: What APIs do I need?**
A: Mistral (embeddings), Groq (LLM re-ranking/summarization), MongoDB (storage).

**Q: How much does this cost?**
A: Mistral embeddings ~$0.00001/query, Groq LLM ~$0.0001 per re-rank, Mongo Atlas free tier available.

**Q: Can I use a different LLM (not Groq)?**
A: Yes, modify LLMService.ts to use your LLM provider (OpenAI, Anthropic, etc).

---

## 📞 Support

- **Documentation**: Start with E2E_IMPLEMENTATION_SUMMARY.md
- **Troubleshooting**: Check E2E_PIPELINE_CONFIG.md "Troubleshooting" section
- **API Issues**: See END_TO_END_PIPELINE.md "Error Handling & Fallback"
- **Testing Issues**: See E2E_PIPELINE_TESTS.md
- **Deployment Issues**: See E2E_PIPELINE_CONFIG.md "Deployment" section

---

## 🗺️ Navigation Map

```
You are here: docs/
├── README.md (this file) ⬅️
├── E2E_IMPLEMENTATION_SUMMARY.md (start here!)
├── END_TO_END_PIPELINE.md (detailed spec)
├── E2E_PIPELINE_CONFIG.md (setup & config)
├── E2E_LLM_PROMPTS.md (ranking strategy)
├── E2E_PIPELINE_TESTS.md (testing)
├── ATLAS_SEARCH_INDEXES.md (BM25)
├── VECTOR_SEARCH_CONFIG.md (vector search)
├── README_PROMPTS.md (legacy)
├── MONGODB_SETUP.md (legacy)
├── copilot_instructions.md (legacy)
└── prompts/ (legacy prompt examples)
```

---

**Last Updated**: 2025-01-20  
**Version**: 1.0.0  
**Status**: Production Ready
