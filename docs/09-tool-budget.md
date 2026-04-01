# Tool Budget & Optimization — Quản lý chi phí và hiệu suất Tools

> **Phase 3.3** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Actions** — tối ưu "model làm được gì" trong giới hạn token budget
>
> Nguồn: Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477), Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), GEMS [arxiv:2603.03212](https://arxiv.org/abs/2603.03212), [Anthropic — Advanced Tool Use](https://www.anthropic.com/engineering/advanced-tool-use), [Progressive Disclosure MCP](https://matthewkruczek.ai/blog/progressive-disclosure-mcp-servers.html), [arxiv:2603.22862](https://arxiv.org/abs/2603.22862), [arxiv:2511.01854](https://arxiv.org/abs/2511.01854)

---

## Mục lục

1. [Tool Budget là gì?](#1-tool-budget-là-gì)
2. [Tại sao Tool Budget là Phase 3.3?](#2-tại-sao-tool-budget-là-phase-33)
3. [Too Many Tools = Bad — Bằng chứng định lượng](#3-too-many-tools--bad--bằng-chứng-định-lượng)
4. [Token Cost của Tool Definitions](#4-token-cost-của-tool-definitions)
5. [Instruction Budget cho Tool Descriptions](#5-instruction-budget-cho-tool-descriptions)
6. [5 Progressive Disclosure Patterns](#6-5-progressive-disclosure-patterns)
7. [CLI Wrappers thay MCP](#7-cli-wrappers-thay-mcp)
8. [Tool Pruning — Chiến lược cắt tỉa](#8-tool-pruning--chiến-lược-cắt-tỉa)
9. [Code-as-Tools — Pattern nâng cao](#9-code-as-tools--pattern-nâng-cao)
10. [Tool Retrieval — Tìm đúng tool ở quy mô lớn](#10-tool-retrieval--tìm-đúng-tool-ở-quy-mô-lớn)
11. [Thiết kế Tool Budget cho Harness](#11-thiết-kế-tool-budget-cho-harness)
12. [Anti-patterns](#12-anti-patterns)
13. [Nguồn tham khảo](#13-nguồn-tham-khảo)

---

## 1. Tool Budget là gì?

### Định nghĩa

> **Tool Budget** = tổng lượng tokens và cognitive capacity mà tool definitions chiếm trong context window — quyết định bao nhiêu "không gian" còn lại cho task thực tế.

### Phép ẩn dụ

```
Context window = Ba lô đi phượt (dung tích cố định)

Tool definitions = Dụng cụ mang theo
  → Mang quá nhiều dụng cụ → không còn chỗ cho đồ ăn, nước uống (task content)
  → Mang đủ dụng cụ thiết yếu → vẫn còn chỗ cho mọi thứ cần thiết

Tool Budget = Kế hoạch đóng gói
  → Chọn dụng cụ nào mang?
  → Dụng cụ nào có thể gửi trước, lấy khi cần? (progressive disclosure)
  → Dụng cụ nào 1 cái thay được 5 cái? (consolidation)
  → Dụng cụ nào không cần mang — mượn tại chỗ? (CLI)
```

### Công thức cơ bản

```
Total context budget = System prompt + Tool definitions + Conversation history + Task content
                                        ↑
                              Phần CẦN OPTIMIZE
                              (Phase 3.3 tập trung vào đây)
```

---

## 2. Tại sao Tool Budget là Phase 3.3?

### Mối liên hệ

```
Phase 3.1: Tool System  → THIẾT KẾ tools (function calling, routing, definitions)
Phase 3.2: MCP          → CHUẨN HÓA cách expose tools (protocol, primitives)
Phase 3.3: Tool Budget  → TỐI ƯU chi phí & hiệu suất tools ← BẠN ĐANG Ở ĐÂY
```

Tool Budget dựa trên hiểu biết từ:
- Phase 1.2 (Context Window Management): biết context window giới hạn ra sao
- Phase 1.3 (Progressive Disclosure): nguyên tắc "short map upfront + deeper on demand"
- Phase 3.1 (Tool System): biết tool definition anatomy, token cost per tool
- Phase 3.2 (MCP): biết Tool Search, defer_loading

Tool Budget ảnh hưởng đến:
- Phase 4 (Control Flow): tool budget ảnh hưởng lượng turns agent có thể thực hiện
- Phase 6 (Observability): monitoring token consumption là metric quan trọng
- Phase 7 (Long-running): multi-hour sessions cần budget management nghiêm ngặt

---

## 3. Too Many Tools = Bad — Bằng chứng định lượng

### Tại sao nhiều tools giảm performance?

**3 nguyên nhân chính:**

```
1. CONTEXT CONSUMPTION
   Mỗi tool definition chiếm tokens
   50 tools × 200 tokens/tool = 10,000 tokens "mất" vào definitions
   → Ít tokens còn lại cho task content

2. SELECTION CONFUSION
   Model bị overwhelmed với nhiều options
   → Chọn sai tool, hoặc không chắc nên dùng tool nào
   → Accuracy giảm mạnh sau 20-25 tools

3. "LOST IN THE MIDDLE" EFFECT
   Với context dài, model khó attend thông tin ở giữa
   → Tool definitions bị "chìm" trong 200K context
   → Model miss tools phù hợp
```

### Bằng chứng token consumption

| Tool count | Token cost | % of 200K context |
|---|---|---|
| 40 tools | ~43,300 tokens | 21.7% |
| 200 tools | ~261,700 tokens | **130.9%** (vượt!) |
| 400 tools | ~405,100 tokens | **202.6%** (vượt gấp đôi!) |

> 400 tools **vượt quá** Claude's 200K context window chỉ từ tool schemas — chưa tính bất kỳ task content nào.
> 200 tools chiếm hơn **25%** available budget trước khi bắt đầu làm việc.

### Bằng chứng accuracy degradation

| Metric | Giá trị |
|---|---|
| Ngưỡng optimal | < 10 tools |
| Ngưỡng acceptable | 10-20 tools (cần descriptions rất rõ) |
| Ngưỡng suy giảm | > 20-25 tools |
| Opus 4 without Tool Search | **49%** accuracy |
| Opus 4 with Tool Search | **74%** accuracy (+25 points) |
| Opus 4.5 without Tool Search | **79.5%** accuracy |
| Opus 4.5 with Tool Search | **88.1%** accuracy (+8.6 points) |
| OpenAI hard limit | 128 tools per agent |

> Berkeley Function Calling Leaderboard chỉ test trung bình **3 tools per test**. Degradation ở 50+ tools hầu như chưa được benchmark — production teams discover it empirically.

### Composer 2: Chứng minh "ít mà chất"

> Cursor Composer 2 chỉ dùng **"a small set of general tools"**: read/edit files, run shell, grep, web search. Ít tool nhưng powerful.
> — [arxiv:2603.24477](https://arxiv.org/abs/2603.24477)

```
Composer 2 (6 tools):  61.3 CursorBench → vượt Claude Opus 4.6 (58.2)
→ Bài học: quality over quantity
```

---

## 4. Token Cost của Tool Definitions

### System prompt overhead (cố định)

Khi bất kỳ tool nào được cung cấp, API prepend hidden system prompt:

| Model | `auto` / `none` | `any` / `tool` |
|---|---|---|
| Claude Opus 4.x, Sonnet 4.x, Haiku 4.5 | **346 tokens** | **313 tokens** |
| Claude Haiku 3.5 | 264 tokens | 340 tokens |

Đây là base cost — cộng thêm mỗi tool's name + description + schema.

### Per-tool token budget

| Tool complexity | Tokens per tool | Ví dụ |
|---|---|---|
| Minimal | ~30–50 | name + 1-line description |
| Typical | ~100–200 | 3–4 sentence description + 2–3 params |
| Heavy | ~300–500 | Long description + nested schema + examples |

### Impact theo context window

| Scenario | Token cost | % of 32K | % of 200K |
|---|---|---|---|
| 5 minimal tools | ~250 | 0.8% ✅ | 0.1% ✅ |
| 15 typical tools | ~1,500 | 4.7% ✅ | 0.8% ✅ |
| 50 heavy tools | ~20,000 | **62.5%** ❌ | 10% ⚠️ |
| 100+ MCP tools | ~20,000+ | **62.5%+** ❌ | 10%+ ⚠️ |

### Tính toán nhanh

```python
def estimate_tool_tokens(tools: list[dict]) -> int:
    """Rough estimate of token cost for tool definitions"""
    import json
    total = 346  # base system prompt overhead
    for tool in tools:
        total += len(json.dumps(tool)) // 4  # ~4 chars/token
    return total
```

---

## 5. Instruction Budget cho Tool Descriptions

### Khái niệm

Tool descriptions tiêu thụ **instruction budget** — cognitive capacity mà model có để xử lý directives. Quá nhiều instructions = model kém hơn (xem `01-system-prompt.md`).

### 4 kỹ thuật tối ưu

#### 5.1 Trim Verbose Descriptions

```json
// BEFORE (150 tokens):
{"description": "This powerful tool allows you to search through the codebase using
regex patterns or plain text strings. It will recursively scan all files in the
specified directory and return matching lines with line numbers..."}

// AFTER (30 tokens):
{"description": "Grep: regex/text search in files. Returns matching lines with line numbers."}
```

**Rule of thumb:** Giữ core use case, bỏ fluff. 150 tokens → 30 tokens mất rất ít routing accuracy.

#### 5.2 Consolidate Related Tools

```json
// BEFORE: 5 tools × 100 tokens = 500 tokens
linear_create_issue, linear_update_issue, linear_close_issue,
linear_get_issue, linear_list_issues

// AFTER: 1 tool × 150 tokens = 150 tokens (70% reduction)
{
  "name": "linear",
  "description": "Linear issue management. Actions: create, update, close, get, list",
  "parameters": {
    "action": {"enum": ["create", "update", "close", "get", "list"]},
    "...": "..."
  }
}
```

#### 5.3 Shared Context Lifting

Nếu 10 tools đều access cùng API → đặt API info vào system prompt **1 lần** thay vì lặp lại trong mỗi tool description.

```
BEFORE: Mỗi tool description chứa: "Requires API key. Base URL: https://api.service.com/v1"
→ 10 tools × 15 tokens = 150 tokens lãng phí

AFTER: System prompt: "All service tools use API key from env and base URL https://api.service.com/v1"
→ 15 tokens 1 lần, tool descriptions bỏ info trùng lặp
```

#### 5.4 Minimize Optional Parameters

```
Mỗi optional param ≈ gấp đôi grammar state space
→ Mark fields "required" wherever possible
→ Tránh recursive schemas — flatten hierarchical structures
→ Dùng additionalProperties: false cho strict validation
```

---

## 6. 5 Progressive Disclosure Patterns

Progressive disclosure = **"chỉ show khi cần"** — áp dụng cho tools giống như layered AGENTS.md (xem `03-progressive-disclosure.md`).

### Pattern 1: Two-Stage

```
Stage 1: Minimal listing (tool names + 1-line descriptions)
  → ~100 tokens/tool
  → Model đọc danh sách, quyết định tool nào cần

Stage 2: On-demand schema fetch trước invocation
  → Full JSON schema chỉ load khi model quyết định gọi
```

**Kết quả:** 96% token reduction; 1 extra round-trip per new tool.

### Pattern 2: Strata (Klavis AI)

4-stage funnel:

```
Intent recognition → Category navigation → Action names → Full schema
         ↓                    ↓                   ↓              ↓
   "Tôi cần tạo     "GitHub category"    "create_issue"    Full JSON schema
    issue trên                                              + parameters
    GitHub"
```

**Kết quả:** 83%+ workflow success rate, 13–15% accuracy improvement.

### Pattern 3: Gram (Speakeasy)

Embeddings-based semantic search trả tools ranked by similarity.

```
Query: "create a bug report"
         ↓
Embedding search qua tool descriptions
         ↓
Top-k results: [github_create_issue (0.95), jira_create_task (0.87), ...]
```

**Kết quả:** ~30% fewer tokens so với hierarchical alternatives cho simple tasks.

### Pattern 4: Tree

Filesystem-like navigation — path-based queries mirror developer conventions.

```
tools/
├── github/
│   ├── issues/
│   │   ├── create
│   │   ├── list
│   │   └── update
│   └── prs/
│       ├── create
│       └── merge
└── slack/
    ├── send_message
    └── list_channels
```

**Kết quả:** Tốt cho tools organized by service/resource hierarchy.

### Pattern 5: Skills (3-level)

```
Level 1: Skill metadata index (~100 tokens/skill)
  → Tên, trigger conditions, mô tả ngắn
  → LUÔN trong context

Level 2: Skill instructions (< 5,000 tokens)
  → Hướng dẫn chi tiết
  → Load khi agent nhận diện cần skill

Level 3: Full tool schemas (variable)
  → JSON schemas đầy đủ
  → Load chỉ khi execute
```

**Kết quả:** Composability tốt, intermediate filtering, không context pollution.

> GEMS (Shanghai AI Lab, 2026) implement chính xác pattern này với Agent Skill module — on-demand loading cho domain-specific expertise. Kết quả: 6B model vượt Nano Banana 2 nhờ agentic harness.
> — [arxiv:2603.03212](https://arxiv.org/abs/2603.03212)

### Benchmark tổng hợp

| Implementation | Token reduction |
|---|---|
| Anthropic code-as-tools | 150,000 → 2,000 tokens (**98.7%**) |
| Tool Search (Anthropic) | **~85%** reduction |
| Two-Stage pattern | **96%** reduction |
| Overall progressive disclosure | **85–100×** reduction |

---

## 7. CLI Wrappers thay MCP

### Ý tưởng

Thay vì MCP server với N tool definitions (tốn N × tokens), expose functionality qua CLI mà agent gọi bằng `bash` tool (đã có sẵn, zero extra definitions).

### Ví dụ

```bash
# Thay vì 10 MCP tool definitions cho Linear...
# CLI wrapper: 1 tool (bash) + vài dòng instructions

$ linear issue create --title "Bug in auth" --team BACKEND --priority 1
$ linear issue list --status "In Progress"
$ linear issue update LIN-42 --status "Done"

# Thay vì MCP tools cho Playwright...
$ playwright test --headed --project=chromium tests/auth.spec.ts
$ playwright screenshot --full-page https://example.com out.png
```

### Decision Matrix

| Approach | Token cost | Type safety | Discoverability | Stability |
|---|---|---|---|---|
| Full MCP (default) | High | Structured JSON | Excellent | Stable |
| CLI via bash | **Minimal** | None (string) | Manual | Stable |
| MCP + Tool Search | Low | Structured JSON | Excellent | Beta |
| ENABLE_TOOL_SEARCH | Minimal | Structured JSON | Good | Experimental |

### Khi nào dùng CLI?

```
✅ CLI first khi:
  → Service có CLI tool sẵn (git, npm, docker, kubectl, linear, gh)
  → Output là text đơn giản
  → Không cần structured parsing phức tạp
  → Token budget chật

❌ MCP khi:
  → Cần structured data (JSON responses)
  → Cần resources (data layer riêng biệt)
  → Cần elicitations (server hỏi user)
  → Không có CLI alternative (custom APIs)
```

### Key architectural difference

> Với CLI, DOM/binary/output **không tự inject** vào LLM context trừ khi agent explicitly reads output file — **ngăn accidental context pollution**.
>
> Với MCP, tool results tự động trả về context → risk context pollution nếu output lớn.

---

## 8. Tool Pruning — Chiến lược cắt tỉa

### Nguyên tắc: Chỉ load tools cần thiết cho session hiện tại

### 8.1 Static Pruning

Tắt hẳn MCP servers theo context:

```json
// Dev session: cần coding tools
{"enabled": ["filesystem", "bash", "github"], "disabled": ["slack", "email", "calendar"]}

// Review session: cần communication tools
{"enabled": ["github", "slack"],              "disabled": ["filesystem", "bash"]}
```

### 8.2 Dynamic / Intent-based Pruning

Harness tự load tools dựa trên task classification:

```python
def get_tools_for_task(task: str) -> list[Tool]:
    tools = [bash_tool, read_tool, edit_tool]  # always loaded

    if any(kw in task.lower() for kw in ["pr", "github", "commit"]):
        tools.extend(github_mcp_tools)
    if any(kw in task.lower() for kw in ["database", "query", "sql"]):
        tools.extend(db_mcp_tools)
    if any(kw in task.lower() for kw in ["test", "playwright", "e2e"]):
        tools.extend(testing_tools)

    return tools
```

### 8.3 Tool Context Switching

Reset và reload tools giữa tasks:

```
Task 1 (code):           [bash, read, edit, github]
                         ↓ task complete, reset tools
Task 2 (data analysis):  [bash, read, python_repl, sql]
                         ↓ pruned github, added python_repl + sql
Task 3 (deployment):     [bash, docker, kubectl, github]
                         ↓ pruned python_repl + sql, added docker + kubectl
```

### Impact

> Dynamic toolset approaches that avoid loading unused MCP tool definitions reduced token consumption by an average of **96% for inputs** and **90% for total usage** in production deployments.

---

## 9. Code-as-Tools — Pattern nâng cao

### Ý tưởng

Thay vì model gọi tools one-by-one (mỗi call = 1 round-trip), model viết **code** orchestrate nhiều tool calls trong 1 `code_execution` block. Intermediate results ở trong sandbox, không pollute context.

### Cơ chế

```
Traditional: 20 sequential tool calls = 20 round-trips
  Model → tool_call_1 → result_1 → Model → tool_call_2 → result_2 → ... (20 lần)

Code-as-tools: 1 code block = 1 round-trip
  Model → code_execution("""
    result_1 = tool_call_1()
    result_2 = tool_call_2(result_1)
    ...
    return final_result
  """) → final_result
```

### Benchmark (Anthropic)

| Metric | Traditional | Code-as-tools |
|---|---|---|
| Token usage | 43,588 | **27,297** (37% reduction) |
| Round-trips | 19+ | **1** |
| GIA benchmark | 46.5% | **51.2%** |
| Context pollution | High | **Minimal** |

### Liên hệ với AutoHarness

> AutoHarness (Google, 2026) đẩy concept này xa hơn: **code-as-policy** — model sinh toàn bộ policy bằng code, **zero LLM calls at runtime**. Code-as-policy đạt reward cao hơn cả Gemini-2.5-Pro và GPT-5.2-High trên 16 TextArena games.
> — [arxiv:2603.03329](https://arxiv.org/abs/2603.03329)

---

## 10. Tool Retrieval — Tìm đúng tool ở quy mô lớn

### Vấn đề ở quy mô 1,000+ tools

Khi tool catalogue lên tới hàng ngàn APIs, **native LLM selection** (đọc descriptions, chọn match) không còn hoạt động. Cần retrieval system chuyên biệt.

### Research: Tool-to-Agent Retrieval

> Tool-to-Agent Retrieval (2025) đạt **+19.4% Recall@5** và **+17.7% nDCG@5** so với SOTA trên LiveMCPBench — benchmark cho MCP tool retrieval — bằng embedding-based joint tool+agent retrieval.
> — [arxiv:2511.01854](https://arxiv.org/abs/2511.01854)

### Research: Evolution of Tool Use

> Evolution of Tool Use in LLM Agents (2026) nhận định: paradigm shift từ **single-tool selection** sang **dependency-aware combinatorial decision-making** ở quy mô 1,000s of APIs. Tương lai không chỉ chọn 1 tool mà phải plan chuỗi tools interdependent.
> — [arxiv:2603.22862](https://arxiv.org/abs/2603.22862)

### 3 cấp độ tool retrieval

```
Level 1: Native LLM Selection (< 25 tools)
  → Model đọc descriptions, chọn match
  → Đơn giản, không cần infra thêm

Level 2: Tool Search / Progressive Disclosure (25-10,000 tools)
  → Anthropic Tool Search (regex / BM25)
  → 5 progressive disclosure patterns
  → Xem Phase 3.2 (MCP) và Section 6 ở trên

Level 3: Retrieval-Augmented Tool Selection (1,000+ tools)
  → Embed tool descriptions trong vector store
  → Retrieve top-k per user query
  → Construct tools array dynamically
  → +19.4% Recall@5 so với SOTA
```

---

## 11. Thiết kế Tool Budget cho Harness

### Quy trình 5 bước

```
Step 1: Inventory & Measure
  → Liệt kê tất cả tools cần thiết
  → Đo token cost từng tool (estimate_tool_tokens)
  → Tính tổng: context window - tool cost = remaining budget

Step 2: Target Budget
  → Context 200K → tool budget max 10% = 20K tokens
  → Context 32K → tool budget max 5% = 1,600 tokens
  → Rule: càng ít càng tốt, aim for < 5%

Step 3: Optimize
  → Trim descriptions (Section 5.1)
  → Consolidate related tools (Section 5.2)
  → Lift shared context (Section 5.3)
  → CLI thay MCP khi có thể (Section 7)

Step 4: Progressive Disclosure
  → > 20 tools? → Tool Search (defer_loading)
  → > 100 tools? → Skills pattern (3-level)
  → > 1,000 tools? → Retrieval-augmented selection

Step 5: Prune & Monitor
  → Static pruning: tắt servers không cần
  → Dynamic pruning: load tools theo task
  → Monitor: log tool usage, phát hiện unused tools
  → Iterate: remove tools không ai dùng
```

### Checklist nhanh

```
□ Total tool tokens < 10% context window?
□ Mỗi tool description < 200 tokens?
□ Không có tools trùng lặp functionality?
□ CLI đã dùng cho mọi service có CLI?
□ Progressive disclosure cho > 20 tools?
□ Unused tools đã bị pruned?
□ Tool usage đang được monitored?
```

### Ví dụ: Budget breakdown cho coding agent

```
Context window: 200,000 tokens

Budget allocation:
  System prompt:      2,000 tokens  (1%)
  Tool definitions:   3,000 tokens  (1.5%)  ← 6 tools × 500 avg
  Conversation:      45,000 tokens  (22.5%)
  Task content:     150,000 tokens  (75%)   ← Maximum cho actual work

Tools loaded:
  1. read_file     (~400 tokens)
  2. edit_file     (~500 tokens)
  3. bash          (~300 tokens)
  4. grep_search   (~400 tokens)
  5. semantic_search (~500 tokens)
  6. web_search    (~400 tokens)
  Total: ~2,500 tokens + 346 overhead = ~2,846 tokens ✅
```

---

## 12. Anti-patterns

### 12.1 Token Blindness

```
❌ Không đo token cost trước khi thêm tools
   → "Thêm 20 MCP tools nữa cho tiện"
   → Surprise: 20 × 300 = 6,000 tokens mất

✅ Đo trước, budget sau
   → estimate_tool_tokens() trước mỗi change
   → Set hard limit: tool tokens < 10% context
```

### 12.2 Description Bloat

```
❌ Copy-paste full API docs vào tool description
   → 500+ tokens per tool
   → Instruction budget cạn kiệt

✅ Minimal viable description
   → Core use case + when to use + when NOT to use
   → Aim: 100-150 tokens/tool
   → Full docs → system prompt hoặc on-demand fetch
```

### 12.3 No Progressive Disclosure

```
❌ Load tất cả 200 tools lúc startup
   → 200 × 200 = 40,000 tokens wasted
   → Accuracy: < 50%

✅ defer_loading: true + tool_search
   → ~500 tokens overhead
   → Accuracy: +25 points (Opus 4)
```

### 12.4 MCP When CLI Suffices

```
❌ Viết MCP server cho git operations
   → 10 tools × 200 tokens = 2,000 tokens

✅ Dùng git CLI qua bash tool
   → 0 extra tokens for definitions
   → "Use git CLI for version control" — 1 dòng instruction
```

### 12.5 Never Pruning

```
❌ Thêm tools theo thời gian, không bao giờ bớt
   → Tool set phình to, token budget leak
   → "Tool debt" — tương tự tech debt

✅ Review tool usage monthly
   → Tools không ai gọi trong 30 ngày → disable
   → Tools ít dùng → chuyển sang defer_loading
```

### 12.6 Ignoring Round-trip Cost

```
❌ 20 sequential tool calls = 20 round-trips
   → Mỗi round-trip = latency + tokens cho model reasoning
   → Tổng cost cao hơn nhiều so với tool definitions

✅ Code-as-tools cho complex workflows
   → 1 code_execution block = 1 round-trip
   → 37% token reduction, 19× fewer round-trips
```

---

## 13. Nguồn tham khảo

### Research Papers

| Paper / Source | Key Finding |
|---|---|
| Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477) | 5-6 general tools → 61.3 CursorBench; "small set of general tools" philosophy |
| Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052) | Harness search sử dụng 4× ít context tokens; adaptive access > monolithic packing |
| GEMS [arxiv:2603.03212](https://arxiv.org/abs/2603.03212) | Agent Skill: on-demand loading, 3-level progressive disclosure |
| AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329) | Code-as-policy: zero LLM calls at runtime, vượt GPT-5.2-High |
| Evolution of Tool Use [arxiv:2603.22862](https://arxiv.org/abs/2603.22862) | Paradigm shift: single-tool → dependency-aware combinatorial decision ở 1,000s APIs |
| Tool-to-Agent Retrieval [arxiv:2511.01854](https://arxiv.org/abs/2511.01854) | +19.4% Recall@5, +17.7% nDCG@5 trên LiveMCPBench |
| Speculative Tool Execution [arxiv:2603.18897](https://arxiv.org/abs/2603.18897) | Pattern-aware speculative execution giảm tool-call latency |
| Tool Invocation Reliability [arxiv:2601.16280](https://arxiv.org/abs/2601.16280) | Diagnostic framework cho tool invocation failures trong multi-agent |

### Thực hành & Docs

| Source | Nội dung |
|---|---|
| [Anthropic — Advanced Tool Use](https://www.anthropic.com/engineering/advanced-tool-use) | Tool Search: 85% reduction; code-as-tools: 37% reduction |
| [Anthropic — Writing Tools for Agents](https://docs.anthropic.com/en/docs/build-with-claude/tool-use/overview) | Consolidation, naming, response-shaping best practices |
| [Progressive Disclosure MCP](https://matthewkruczek.ai/blog/progressive-disclosure-mcp-servers.html) | 85–100× reduction qua 5 patterns; benchmark chi tiết |
| [Claude Code MCP Flag](https://paddo.dev/blog/claude-code-hidden-mcp-flag/) | ENABLE_TOOL_SEARCH: recover 31.7k–70k tokens |

---

## Tiếp theo

- **Phase 4: Control Flow** → `08-control-flow.md` — ReAct pattern, hooks, skills, multi-agent orchestration
- **Phase 5: Safety** → permissions, verification, structural safety
- **Phase 6: Observability** → logging, tracing, token consumption monitoring

---

*Research compiled April 2026 từ: Composer 2 (Cursor) · Meta-Harness (Stanford) · GEMS (Shanghai AI Lab) · AutoHarness (Google DeepMind) · Anthropic Advanced Tool Use · Progressive Disclosure MCP Benchmark · Tool-to-Agent Retrieval · Evolution of Tool Use in LLM Agents*
