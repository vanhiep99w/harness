# Retrieval (RAG) — Cung cấp tri thức đúng lúc cho Agent

> **Phase 2.2** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Context Engineering** — quyết định "model biết gì"
>
> Nguồn: Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), LLM Readiness [arxiv:2603.27355](https://arxiv.org/abs/2603.27355), NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723), GEMS [arxiv:2603.28088](https://arxiv.org/abs/2603.28088), Anthropic, Cursor, GraphRAG (Microsoft), RAGAS

---

## Mục lục

1. [RAG là gì?](#1-rag-là-gì)
2. [Tại sao RAG là Phase 2.2?](#2-tại-sao-rag-là-phase-22)
3. [RAG Pipeline — Retrieve → Augment → Generate](#3-rag-pipeline--retrieve--augment--generate)
4. [Indexing — Chuẩn bị knowledge cho retrieval](#4-indexing--chuẩn-bị-knowledge-cho-retrieval)
5. [Vector Search — Tìm theo nghĩa](#5-vector-search--tìm-theo-nghĩa)
6. [Keyword Search — Tìm theo từ khóa](#6-keyword-search--tìm-theo-từ-khóa)
7. [Hybrid Search — Kết hợp vector + keyword](#7-hybrid-search--kết-hợp-vector--keyword)
8. [Knowledge Graphs — Structured context (GraphRAG)](#8-knowledge-graphs--structured-context-graphrag)
9. [Codebase Indexing — RAG cho code](#9-codebase-indexing--rag-cho-code)
10. [Agentic RAG — Agent tự quyết khi nào retrieve](#10-agentic-rag--agent-tự-quyết-khi-nào-retrieve)
11. [Reranking & Post-retrieval](#11-reranking--post-retrieval)
12. [Evaluation — Đo lường RAG quality](#12-evaluation--đo-lường-rag-quality)
13. [Thực hành: Thiết kế RAG cho Coding Agent](#13-thực-hành-thiết-kế-rag-cho-coding-agent)
14. [Anti-patterns](#14-anti-patterns)
15. [Nguồn tham khảo](#15-nguồn-tham-khảo)

---

## 1. RAG là gì?

### Định nghĩa

> **RAG (Retrieval-Augmented Generation)** = kỹ thuật **tìm kiếm thông tin liên quan từ nguồn bên ngoài** và **inject vào context** trước khi model generate response. Model không cần "nhớ" mọi thứ — nó "tra cứu" khi cần.

### Phép ẩn dụ

```
LLM thuần túy = sinh viên thi mở sách nhưng KHÔNG CÓ sách
  → Phải dựa vào "kiến thức trong đầu" (training data)
  → Có thể sai, outdated, hallucinate

LLM + RAG = sinh viên thi mở sách VÀ CÓ sách chính xác
  → Tra cứu trước khi trả lời
  → Grounded trong facts thực tế
  → Ít hallucinate hơn
```

### RAG vs Fine-tuning vs Prompt Engineering

| Approach | Cách hoạt động | Best for | Cost |
|----------|----------------|----------|------|
| **Prompt Engineering** | Nhồi info vào prompt | Simple tasks, few facts | Thấp |
| **RAG** | Retrieve từ KB dynamically | Large/changing knowledge | Trung bình |
| **Fine-tuning** | Retrain model weights | Domain-specific behavior | Cao |

```
Quy tắc chọn:
  Knowledge < 10 pages    → Prompt engineering (nhồi vào context)
  Knowledge < 10,000 pages → RAG (retrieve on-demand)
  Knowledge = core behavior → Fine-tuning (change model itself)
```

---

## 2. Tại sao RAG là Phase 2.2?

### Mối liên hệ với các Phase khác

```
Phase 2.1: Memory       → Agent "nhớ" gì đã trải qua
Phase 2.2: RAG          → Agent "tra cứu" kiến thức bên ngoài ← BẠN ĐANG Ở ĐÂY
Phase 2.3: State Mgmt   → Agent "theo dõi" task progress
```

RAG phụ thuộc Memory (2.1) vì:
- Agent cần **nhớ** đã retrieve gì trước đó (tránh re-retrieve)
- Memory quản lý **khi nào** inject retrieved docs (progressive disclosure)
- Episodic memory giúp agent tránh **failed retrieval patterns**

RAG cung cấp foundation cho:
- Phase 3 (Tools): Tool definitions cũng cần RAG-like loading
- Phase 4.3 (Skills): Skill search = specialized form of RAG

---

## 3. RAG Pipeline — Retrieve → Augment → Generate

### 3.1 Naive RAG (cơ bản)

```
User Query
    │
    ▼
┌──────────┐     ┌──────────┐     ┌──────────┐
│  RETRIEVE │────►│ AUGMENT  │────►│ GENERATE │
│           │     │          │     │          │
│ Vector DB │     │ Inject   │     │ LLM      │
│ search    │     │ docs vào │     │ generate │
│ top-k     │     │ context  │     │ response │
└──────────┘     └──────────┘     └──────────┘

Ví dụ:
  User: "Cách connect PostgreSQL trong FastAPI?"
  Retrieve: Tìm 5 docs liên quan từ knowledge base
  Augment: Inject 5 docs vào context trước user message
  Generate: Model trả lời dựa trên docs + knowledge
```

### 3.2 Advanced RAG (production)

```
User Query
    │
    ▼
┌──────────┐     Không cần retrieve?
│  ROUTER  │─────────────────────────►  Direct LLM Response
│          │
│ Classify │     Cần retrieve?
│ query    │──────────┐
└──────────┘          │
                      ▼
              ┌───────────────┐
              │ QUERY PLANNING│
              │               │
              │ Decompose     │    "Câu hỏi phức tạp → nhiều sub-queries"
              │ Rewrite       │    "Rephrase cho search-friendly"
              │ Expand        │    "Thêm synonyms, related terms"
              └───────┬───────┘
                      │
     ┌────────────────┼────────────────┐
     ▼                ▼                ▼
┌─────────┐    ┌──────────┐    ┌────────────┐
│ VECTOR  │    │ KEYWORD  │    │ KNOWLEDGE  │
│ SEARCH  │    │ SEARCH   │    │ GRAPH      │
│         │    │ (BM25)   │    │ (GraphRAG) │
│ Semantic│    │ Exact    │    │ Relations  │
│ matching│    │ matching │    │ traversal  │
└────┬────┘    └────┬─────┘    └─────┬──────┘
     │              │                │
     └──────────────┼────────────────┘
                    ▼
            ┌───────────────┐
            │  RERANKER     │     Cross-encoder rerank
            │               │     Filter noise
            │  Score +      │     Top-k final
            │  Deduplicate  │
            └───────┬───────┘
                    ▼
            ┌───────────────┐
            │  AUGMENT      │     Inject into context
            │               │     With metadata (source, page)
            │  Format for   │
            │  LLM          │
            └───────┬───────┘
                    ▼
            ┌───────────────┐     ┌─────────────────┐
            │  GENERATE     │────►│  VERIFY          │
            │  LLM response │     │  Check faithful? │
            └───────────────┘     │  Cite sources?   │
                                  └─────────────────┘
```

### 3.3 Tổng kết pipeline stages

| Stage | Mô tả | Tools phổ biến |
|-------|--------|---------------|
| **Router** | Classify: cần retrieve hay direct answer? | LLM classifier, intent detection |
| **Query Planning** | Decompose, rewrite, expand query | LLM-based query generation |
| **Retrieval** | Tìm docs liên quan | Vector DB, BM25, graph traversal |
| **Reranking** | Score + sắp xếp lại kết quả | Cross-encoder (Cohere, Jina) |
| **Augmentation** | Inject docs vào context | Prompt template, structured format |
| **Generation** | LLM generate response dựa trên context | GPT, Claude, Gemini |
| **Verification** | Check faithfulness, add citations | RAGAS, LLM-as-judge |

---

## 4. Indexing — Chuẩn bị knowledge cho retrieval

### 4.1 Chunking — Chia tài liệu thành mảnh

Đây là bước **quan trọng nhất** và thường bị underestimate:

```
Document (10,000 tokens)
    │
    ▼ chunking
┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│Chunk1│ │Chunk2│ │Chunk3│ │Chunk4│ │Chunk5│
│500tok│ │500tok│ │500tok│ │500tok│ │500tok│
└──────┘ └──────┘ └──────┘ └──────┘ └──────┘
    │         │         │         │         │
    ▼         ▼         ▼         ▼         ▼
  embed     embed     embed     embed     embed
    │         │         │         │         │
    └─────────┴─────────┴─────────┴─────────┘
                        │
                   Vector DB
```

### 4.2 Chunking strategies

| Strategy | Cách hoạt động | Ưu/Nhược |
|----------|----------------|----------|
| **Fixed-size** | Cắt mỗi 500 tokens | ✅ Đơn giản | ❌ Cắt giữa ý |
| **Sentence-based** | Cắt theo câu, nhóm N câu | ✅ Tốt hơn | ❌ Câu dài/ngắn không đều |
| **Semantic** | Cắt theo chủ đề (heading, paragraph) | ✅ Tốt nhất | ❌ Phức tạp hơn |
| **Code-aware** | Cắt theo function/class/module | ✅ Tốt cho code | ❌ Cần parser |
| **Recursive** | Thử cắt theo heading → paragraph → sentence | ✅ Adaptive | ❌ Config phức tạp |

### 4.3 Chunking best practices

```
Quy tắc vàng:
  ┌──────────────────────────────────────────────────────┐
  │  1. Chunk size = 256-1024 tokens (sweet spot)        │
  │  2. Overlap 10-20% giữa chunks (giữ context)        │
  │  3. Chunk ≤ 1 chủ đề (single topic per chunk)       │
  │  4. Metadata cho mỗi chunk: source, page, section   │
  │  5. Cho code: chunk theo function/class boundaries   │
  └──────────────────────────────────────────────────────┘
```

### 4.4 Contextual chunking (Anthropic, 2025+)

> Prepend mỗi chunk với tóm tắt vị trí nó trong document gốc:

```
TRƯỚC (chunk đơn lẻ):
  "The function accepts a userId parameter and queries the
   database for matching records. Returns null if not found."

SAU (contextual chunk):
  "This chunk is from src/api/users.ts, function getUserById(),
   which is part of the User Authentication module.
   ---
   The function accepts a userId parameter and queries the
   database for matching records. Returns null if not found."

→ Model hiểu context rộng hơn khi đọc chunk
→ Tăng retrieval accuracy 20-30%
```

---

## 5. Vector Search — Tìm theo nghĩa

### Cách hoạt động

```
1. EMBEDDING: Chuyển text → vector số (1536-3072 dimensions)

   "How to connect PostgreSQL?"
       │
       ▼ embedding model
   [0.023, -0.156, 0.891, ..., 0.042]   ← 1536 numbers

2. SIMILARITY: So sánh cosine similarity giữa query vector và stored vectors

   Query vector: [0.023, -0.156, ...]
       vs
   Chunk 1: [0.019, -0.148, ...]  → similarity: 0.95 ✅ Cao
   Chunk 2: [0.812, 0.334, ...]   → similarity: 0.12 ❌ Thấp
   Chunk 3: [0.021, -0.160, ...]  → similarity: 0.93 ✅ Cao

3. TOP-K: Trả về k chunks có similarity cao nhất
```

### Embedding models (2026)

| Model | Dimensions | Use Case |
|-------|:-:|---------|
| **OpenAI text-embedding-3-large** | 3072 | General purpose, very accurate |
| **OpenAI text-embedding-3-small** | 1536 | Cost-effective, good quality |
| **Cohere embed-v4** | 1024 | Multilingual, efficient |
| **Voyage Code 3** | 1024 | Code-specific, best for codebase |
| **Jina Embeddings v3** | 1024 | Open-source, flexible |

### Ưu và nhược điểm

```
✅ Vector search:
  • Tìm theo NGHĨA, không cần exact match
  • "database connection" matches "DB connectivity issue"
  • Tốt cho natural language queries

❌ Vector search:
  • Yếu với exact terms: "ERR_POOL_EXHAUSTED" → miss
  • Yếu với acronyms: "JWT" có thể miss "JSON Web Token"
  • Yếu với code symbols: "getUserById" → semantic mismatch
  • Cost: embedding + vector DB storage
```

### Vector databases phổ biến

| DB | Type | Best for |
|----|------|----------|
| **Pinecone** | Managed cloud | Production, scale |
| **Weaviate** | Open-source + cloud | Hybrid search native |
| **Qdrant** | Open-source | Performance, filtering |
| **Chroma** | Embedded | Prototyping, local |
| **Turbopuffer** | Serverless | Cursor's choice, fast |
| **pgvector** | Postgres extension | Existing Postgres users |

---

## 6. Keyword Search — Tìm theo từ khóa

### BM25: Thuật toán chuẩn

```
BM25 (Best Matching 25):
  • Tìm theo TỪ KHÓA chính xác
  • Tính relevance dựa trên: term frequency × inverse document frequency
  • Không cần embedding, không cần GPU
  • Rất nhanh, rất chính xác cho exact matches

Ví dụ:
  Query: "ERR_POOL_EXHAUSTED error in connection.ts"
  
  BM25 tìm được:
    ✅ Doc chứa "ERR_POOL_EXHAUSTED" exact match
    ✅ Doc chứa "connection.ts" exact match
  
  Vector search có thể MISS:
    ❌ "ERR_POOL_EXHAUSTED" → vector xa "connection error"
    ❌ Symbol mismatch
```

### Khi nào keyword > vector?

| Scenario | Winner |
|----------|--------|
| Error codes, stack traces | **Keyword** ✅ |
| Function/variable names | **Keyword** ✅ |
| "How does auth work?" | Vector ✅ |
| "Best practices for X" | Vector ✅ |
| "Find all uses of getUserById" | **Keyword** ✅ |
| "Debug deployment issues" | Vector ✅ |

---

## 7. Hybrid Search — Kết hợp vector + keyword

### Tại sao hybrid?

> **Hybrid search = vector (semantic) + keyword (exact) + fusion scoring**
> 
> Chuẩn industry 2026. Không dùng hybrid = suboptimal.

```
Query: "Fix ERR_POOL_EXHAUSTED in database module"

  Vector search results:
    1. "Database connection management guide" (0.89)
    2. "PostgreSQL pooling best practices"    (0.85)
    3. "Connection lifecycle patterns"        (0.82)

  Keyword search results:
    1. "Error: ERR_POOL_EXHAUSTED in pool.ts" (exact match)
    2. "Database module architecture"         (partial match)
    3. "Known issues: pool exhaustion"        (partial match)

  Hybrid (RRF fusion):
    1. "Error: ERR_POOL_EXHAUSTED in pool.ts" ← cả hai đồng ý
    2. "Database connection management guide"  ← vector strong
    3. "Known issues: pool exhaustion"         ← keyword strong

→ Hybrid bắt CẢHAI: semantic meaning + exact terms
→ Hybrid bắt cả symbol exact match lẫn semantic meaning — đặc biệt quan trọng với large codebases
```

### Reciprocal Rank Fusion (RRF)

```
RRF Score = Σ (1 / (k + rank_i))

Với k = 60 (constant), rank_i = vị trí trong mỗi search list

Ví dụ: Doc X ranked #1 in vector, #3 in keyword
  RRF = 1/(60+1) + 1/(60+3) = 0.0164 + 0.0159 = 0.0323

Doc Y ranked #5 in vector, #1 in keyword
  RRF = 1/(60+5) + 1/(60+1) = 0.0154 + 0.0164 = 0.0318

→ Doc X wins (slightly), vì ranked cao ở CẢ HAI
```

---

## 8. Knowledge Graphs — Structured context (GraphRAG)

### Khi nào cần Knowledge Graph?

```
Vector search tốt cho: "Tìm passages liên quan"
Knowledge graph tốt cho: "Hiểu MỐI QUAN HỆ giữa entities"

Ví dụ — Agent cần hiểu codebase architecture:

  Vector search:
    "Show me the auth module" → trả về auth.ts content
    → Nhưng không biết auth.ts DEPENDS ON session.ts
    → Không biết user.ts CALLS auth.ts

  Knowledge graph:
    auth.ts ──uses──► session.ts
    auth.ts ──imports──► jwt-utils.ts
    user.ts ──calls──► auth.ts
    auth.ts ──configuredBy──► .env.AUTH_SECRET

    → Agent hiểu RELATIONSHIPS, không chỉ content
```

### GraphRAG pattern

```
Xây dựng Knowledge Graph:

  1. EXTRACT entities & relations từ docs/code
     "The AuthService uses JWTUtils to validate tokens"
     → (AuthService) ──uses──► (JWTUtils)
     → (AuthService) ──validates──► (tokens)

  2. STORE trong graph database (Neo4j, etc.)

  3. RETRIEVE qua graph traversal:
     Query: "What depends on AuthService?"
     → Traverse: find all nodes connected to AuthService
     → Return: UserController, AdminPanel, TokenRefresher

  4. AUGMENT: Inject graph context + vector results vào prompt
```

### Hybrid: Vector + Graph

```
Production pattern (2026):

  Query: "Refactor authentication flow"

  Step 1: Vector search → find relevant code chunks
  Step 2: Graph traversal → find ALL files connected to auth
  Step 3: Merge results → complete picture

  ┌─── Vector results ──────────┐
  │  auth.service.ts (0.95)     │
  │  auth.middleware.ts (0.88)  │
  └─────────────────────────────┘
           +
  ┌─── Graph results ───────────┐
  │  session.store.ts (depends) │
  │  user.controller.ts (calls) │
  │  token.util.ts (imported)   │
  │  .env (configures)          │
  └─────────────────────────────┘
           =
  Complete refactoring context:
    5 files thay vì 2 files
    → Fewer broken dependencies
    → Safer refactoring
```

---

## 9. Codebase Indexing — RAG cho code

### 9.1 Cursor's Indexing Architecture

> Cursor là ví dụ production tốt nhất cho codebase RAG (2026):

```
Cursor Indexing Pipeline:

  1. SCAN: Merkle tree tracking — hash mọi file
     → Chỉ re-index files đã thay đổi (incremental)
     → Background sync mỗi ~5 phút

  2. CHUNK: Code-aware chunking
     → Parse theo function/class/module boundaries
     → Giữ nguyên code structure (không cắt giữa function)

  3. EMBED: Custom embedding model
     → Code-specific embeddings (hiểu syntax + semantics)
     → Gửi lên Turbopuffer (vector DB)

  4. SEARCH: Hybrid retrieval
     → @Codebase query → vector search + grep
     → Vector: tìm semantic meaning
     → Grep: tìm exact symbols, names

  5. INJECT: Context enrichment
     → Metadata: file path, line range
     → Actual code: resolved locally (privacy!)
     → Inject vào LLM context window
```

### 9.2 Tại sao code cần RAG riêng?

```
Code khác text thông thường:

  1. STRUCTURE matters
     → Function boundaries, imports, exports
     → Class hierarchy, module dependencies
     → Không thể chunk randomly

  2. SYMBOLS matter
     → "getUserById" phải match CHÍNH XÁC
     → Vector search yếu cho symbols → cần grep/keyword

  3. RELATIONSHIPS matter
     → File A imports File B → cần biết khi sửa A hoặc B
     → Type definitions affect multiple files
     → Graph > vector cho relationship queries

  4. FRESHNESS matters
     → Code thay đổi liên tục (commits/minute)
     → INDEX phải update near real-time
     → Stale index = wrong context = bugs
```

### 9.3 Code retrieval strategies

| Strategy | Mô tả | Phù hợp khi |
|----------|--------|-------------|
| **Grep/ripgrep** | Exact text search | Symbol names, error codes, imports |
| **Tree-sitter parse** | AST-based search | Find functions, classes, type defs |
| **Vector embeddings** | Semantic code search | "Find functions related to auth" |
| **Dependency graph** | Import/call graph traversal | Impact analysis, refactoring |
| **Git history** | `git log`, `git blame` | "Who changed this? When? Why?" |
| **Hybrid (all above)** | Combine multiple strategies | Production coding agents |

---

## 10. Agentic RAG — Agent tự quyết khi nào retrieve

### Từ Naive RAG → Agentic RAG

```
NAIVE RAG (2023-2024):
  User hỏi → LUÔN retrieve → inject → generate
  → Retrieve khi không cần = waste tokens
  → Retrieve sai docs = noise

AGENTIC RAG (2025-2026):
  User hỏi → Agent QUYẾT ĐỊNH:
    ┌─ "Tôi đã biết câu trả lời" → Direct answer
    ├─ "Tôi cần tra cứu docs"    → Vector search
    ├─ "Tôi cần xem code cụ thể" → Grep + file read
    ├─ "Câu hỏi phức tạp"       → Multi-step retrieve
    └─ "Kết quả không đủ"       → Retry với query khác
```

### Agentic RAG loop

```
┌──────────────────────────────────────────────────────┐
│                 AGENTIC RAG LOOP                      │
│                                                       │
│  1. PLAN                                              │
│     Agent phân tích query:                           │
│     "Cần retrieval? Loại nào? Từ đâu?"              │
│                                                       │
│  2. RETRIEVE                                          │
│     Agent chọn tool: vector_search / grep / read_file│
│     Thực hiện retrieval                               │
│                                                       │
│  3. REFLECT                                           │
│     Agent đánh giá kết quả:                          │
│     "Có đủ thông tin? Đúng chủ đề? Cần thêm?"      │
│     → Nếu thiếu → quay lại step 2 với query khác    │
│                                                       │
│  4. SYNTHESIZE                                        │
│     Agent tổng hợp thông tin + generate response     │
│     Cite sources nếu cần                              │
│                                                       │
│  5. VERIFY (optional)                                 │
│     Cross-check answer vs retrieved docs             │
│     Check for hallucination                           │
└──────────────────────────────────────────────────────┘
```

### Dynamic retrieval (Agent-as-Retriever)

```
Agent được trang bị retrieval tools:

  tools:
    - vector_search(query, top_k=5)
    - grep_codebase(pattern, file_glob)
    - read_file(path)
    - list_directory(path)
    - git_log(file, n=10)
    - search_docs(query, scope="api|frontend|infra")

Agent tự quyết:
  User: "Why is the login endpoint slow?"

  Agent thinks:
    1. Search code cho login endpoint → grep "login" route
    2. Read endpoint code → read_file(auth/login.ts)
    3. Check for perf issues → search_docs("performance optimization")
    4. Check git history → git_log(auth/login.ts)
    5. Synthesize answer with evidence
```

### Bằng chứng từ research

> **Meta-Harness** [arxiv:2603.28052](https://arxiv.org/abs/2603.28052): Harness tối ưu dùng **4x ít tokens** nhưng tăng +7.7 điểm — chứng minh retrieve ÍT nhưng ĐÚNG > retrieve NHIỀU.

> **LLM Readiness** [arxiv:2603.27355](https://arxiv.org/abs/2603.27355): Retrieval depth k là nút thắt vận hành — tăng k KHÔNG luôn tăng quality. Optimal k phụ thuộc vào task và model.

> **NLAHs** [arxiv:2603.25723](https://arxiv.org/abs/2603.25723): Adapters & Scripts trong NLAH framework cho phép agent tự động trigger retrieval dựa trên stage (planning vs implementation vs verification).

---

## 11. Reranking & Post-retrieval

### Tại sao cần rerank?

```
Initial retrieval (vector search top-20):
  #1: "Database pooling guide"         ← Relevant ✅
  #2: "Connection string formats"       ← Somewhat relevant
  #3: "PostgreSQL vs MySQL comparison" ← NOT relevant ❌
  #4: "Pool exhaustion debugging"      ← VERY relevant ✅✅
  #5: "Database backup strategies"     ← NOT relevant ❌
  ...

SAU reranking (cross-encoder):
  #1: "Pool exhaustion debugging"      ← Promoted! ✅✅
  #2: "Database pooling guide"         ← Stayed ✅
  #3: "Connection lifecycle mgmt"      ← Promoted!
     (filtered out irrelevant results)

→ Reranker loại noise, promote relevant docs
→ Model chỉ nhận HIGH-QUALITY context
```

### Cross-encoder reranking

```
Retrieval (bi-encoder):
  Query → embed → compare vs ALL docs → fast, approximate

Reranking (cross-encoder):
  (Query + Doc) → joint encode → precise score → slow, accurate

Pipeline:
  1. Bi-encoder: retrieve top-100 candidates (fast)
  2. Cross-encoder: re-score top-100 → select top-5 (accurate)
  3. Inject top-5 vào context → LLM generate

→ Best of both: speed of bi-encoder + accuracy of cross-encoder
```

### Post-retrieval processing

| Step | Mô tả | Tại sao |
|------|--------|--------|
| **Deduplication** | Loại chunks trùng lặp hoặc overlap | Tiết kiệm tokens |
| **Ordering** | Đặt docs relevant nhất ở đầu/cuối context | Lost-in-middle (Phase 1.2) |
| **Metadata injection** | Thêm source, page, section cho mỗi chunk | Cho model cite sources |
| **Compression** | Nén docs dài trước khi inject | Giữ context budget |
| **Filtering** | Loại docs dưới relevance threshold | Giảm noise |

---

## 12. Evaluation — Đo lường RAG quality

### RAGAS Framework (standard 2026)

```
4 metrics chính:

  1. FAITHFULNESS (Trung thực)
     "Response có dựa trên retrieved docs không?"
     → Detect hallucination — model bịa thông tin không có trong docs

  2. ANSWER RELEVANCY (Đúng câu hỏi)
     "Response có trả lời đúng câu hỏi không?"
     → Detect off-topic — model trả lời đúng docs nhưng sai câu hỏi

  3. CONTEXT PRECISION (Retrieval chính xác)
     "Docs retrieved có relevant không?"
     → Measure retrieval quality — tìm đúng docs?

  4. CONTEXT RECALL (Retrieval đầy đủ)
     "Có thiếu docs quan trọng không?"
     → Measure retrieval completeness — tìm ĐỦ docs?

┌──────────────────────────────────────────────┐
│           RAGAS Quality Matrix               │
│                                               │
│                  Retrieval                     │
│               Good    Bad                      │
│  Generation  ┌───────┬───────┐                │
│    Good      │ ✅    │ Lucky  │                │
│    Bad       │ Waste │ ❌    │                │
│              └───────┴───────┘                │
│                                               │
│  Mục tiêu: Good retrieval + Good generation  │
└──────────────────────────────────────────────┘
```

### LLM Readiness: Retrieval metrics cho production

> **LLM Readiness Harness** [arxiv:2603.27355](https://arxiv.org/abs/2603.27355) định nghĩa:

```
Readiness Score (R) bao gồm:
  • Retrieval hit@k — docs đúng có nằm trong top-k?
  • Groundedness — response grounded trong retrieved docs?
  • Policy compliance — response tuân thủ business rules?
  • Latency (p95) — retrieval + generation < SLA threshold?
  • Cost per query — embedding + inference cost acceptable?

Hard gates:
  • Policy violation = REJECT release, bất kể score cao
  • Groundedness < 80% = REJECT
  • Latency p95 > 10s = FLAG for review
```

---

## 13. Thực hành: Thiết kế RAG cho Coding Agent

### 13.1 Architecture recommendation

```
┌─── CODING AGENT RAG ARCHITECTURE ─────────────────────┐
│                                                         │
│  Knowledge Sources:                                     │
│    📁 Codebase (indexed, real-time)                    │
│    📄 Documentation (chunked, embedded)                │
│    📋 AGENTS.md / CLAUDE.md (always in context)        │
│    🗃️ Git history (searchable)                         │
│                                                         │
│  Retrieval Tools:                                       │
│    🔍 grep_search(pattern) — exact code search         │
│    🧠 semantic_search(query) — meaning-based search    │
│    📖 read_file(path) — direct file access             │
│    📋 list_dir(path) — directory structure              │
│    📜 git_log(file) — change history                   │
│                                                         │
│  Strategy:                                              │
│    1. AGENTS.md always loaded (procedural memory)      │
│    2. Agent decides which retrieval tool to use        │
│    3. Hybrid: grep for symbols + semantic for concepts │
│    4. Git history for "why was this changed?"          │
│    5. Rerank results before injecting into context     │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 13.2 Implementation checklist

```markdown
## RAG Implementation Checklist

### Indexing
- [ ] Chunk codebase: function/class boundaries
- [ ] Chunk docs: semantic chunking (headings/paragraphs)
- [ ] Embed with code-specific model (Voyage Code 3 or similar)
- [ ] Store in vector DB (Chroma for local, Pinecone for cloud)
- [ ] Setup incremental indexing (watch for file changes)

### Retrieval
- [ ] Implement hybrid search: vector + grep
- [ ] RRF fusion scoring
- [ ] Reranking step (cross-encoder)
- [ ] Top-k tuning: start with k=5, adjust per task type

### Augmentation
- [ ] Contextual chunks: add file path + section context
- [ ] Order: most relevant at TOP of context
- [ ] Metadata: source file, line numbers for each chunk
- [ ] Dedup: remove overlapping chunks

### Agent Integration
- [ ] Agent has retrieval tools (search, read, grep)
- [ ] Agent decides WHEN to retrieve (not always)
- [ ] Agent can retry with different query if results poor
- [ ] Agent cites sources in response

### Evaluation
- [ ] Setup RAGAS metrics (faithfulness, relevancy)
- [ ] Monitor retrieval hit rate
- [ ] Track hallucination rate
- [ ] Measure latency impact of retrieval
```

---

## 14. Anti-patterns

| # | Anti-pattern | Mô tả | Fix |
|:-:|-------------|--------|-----|
| 1 | **Always retrieve** | Retrieve cho MỌI query, kể cả simple | Router: classify query → skip retrieval khi không cần |
| 2 | **Naive chunking** | Fixed-size chunks, cắt giữa function/paragraph | Semantic/code-aware chunking |
| 3 | **Vector only** | Chỉ dùng vector search, bỏ keyword | Hybrid search: vector + BM25/grep |
| 4 | **Too many chunks** | Inject 20 docs vào context | Top-3-5 sau reranking, less is more |
| 5 | **No reranking** | Dùng raw retrieval results | Cross-encoder reranker loại noise |
| 6 | **Stale index** | Index không update khi code thay đổi | Incremental indexing, watch mode |
| 7 | **No metadata** | Chunks không có source info | Thêm file path, line numbers, section headers |
| 8 | **No evaluation** | Không đo retrieval quality | RAGAS metrics, periodic audits |
| 9 | **Retrieve then forget** | Không lưu retrieval results vào memory | Cache successful retrievals (Phase 2.1) |
| 10 | **One-size-fits-all** | Cùng strategy cho code, docs, và data | Specialized strategies per knowledge type |

---

## 15. Nguồn tham khảo

### Papers

| Paper | Relevance cho RAG |
|-------|-------------------|
| [Meta-Harness](https://arxiv.org/abs/2603.28052) (Stanford) | 4x ít tokens = tốt hơn; harness tối ưu retrieval efficiency |
| [LLM Readiness](https://arxiv.org/abs/2603.27355) | Retrieval hit@k + groundedness metrics; readiness scoring |
| [NLAHs](https://arxiv.org/abs/2603.25723) (Tsinghua) | Adapters trigger retrieval; stage-based retrieval strategy |
| [GEMS](https://arxiv.org/abs/2603.28088) | Hierarchical memory cho retrieval: factual raw vs compressed |
| [Focus Agent](https://arxiv.org/abs/2601.07190) | Agent-controlled retrieval: prune + retrieve on-demand |
| [Lost in the Middle](https://arxiv.org/abs/2307.03172) (Stanford) | Position matters: relevant docs ở đầu/cuối context |

### Industry Sources

- [Cursor: Codebase Indexing](https://docs.cursor.com/context/codebase-indexing) — Merkle tree, hybrid search, Turbopuffer
- [Anthropic: Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) — Contextual chunks, +20-30% accuracy
- [Microsoft: GraphRAG](https://microsoft.github.io/graphrag/) — Knowledge graphs cho RAG
- [RAGAS](https://docs.ragas.io/) — Standard framework đo lường RAG quality
- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/) — Knowledge base retrieval patterns
- [LangChain: RAG from Scratch](https://blog.langchain.com/rag-from-scratch/) — Tutorial series

### Liên kết nội bộ

- [Phase 1.2: Context Window](02-context-window-management.md) — Lost in the Middle, context budget
- [Phase 1.3: Progressive Disclosure](03-progressive-disclosure.md) — On-demand loading, tool search
- [Phase 2.1: Memory](04-memory.md) — Hierarchical memory, episodic cache

---

> **Tiếp theo:** Phase 2.3 — State Management — Task state, artifacts, git as state, sprint contracts
