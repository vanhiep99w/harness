# Tool System — Cách Agent Hành Động Với Thế Giới

> **Phase 3.1** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Actions** — quyết định "model làm được gì"
>
> Nguồn: Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477), AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329), llvm-autofix [arxiv:2603.20075](https://arxiv.org/abs/2603.20075), NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723), GEMS [arxiv:2603.03212](https://arxiv.org/abs/2603.03212), Synergy [arxiv:2603.28428](https://arxiv.org/abs/2603.28428), Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), Anthropic, MCP Spec 2025-11-25

---

## Mục lục

1. [Tool System là gì?](#1-tool-system-là-gì)
2. [Tại sao Tool System là Phase 3.1?](#2-tại-sao-tool-system-là-phase-31)
3. [Function Calling — Cơ chế hoạt động](#3-function-calling--cơ-chế-hoạt-động)
4. [Tool Definition — Anatomy & Best Practices](#4-tool-definition--anatomy--best-practices)
5. [Built-in Tools vs Custom Tools](#5-built-in-tools-vs-custom-tools)
6. [Tool Calling Patterns](#6-tool-calling-patterns)
7. [Tool Routing — Model chọn tool nào?](#7-tool-routing--model-chọn-tool-nào)
8. [Domain-Specific Tooling — Bài học từ llvm-autofix](#8-domain-specific-tooling--bài-học-từ-llvm-autofix)
9. [Code-as-Harness — LLM tự sinh tool system](#9-code-as-harness--llm-tự-sinh-tool-system)
10. [Agent Skill — Tool như expertise on-demand](#10-agent-skill--tool-như-expertise-on-demand)
11. [Thiết kế Tool System cho Agent](#11-thiết-kế-tool-system-cho-agent)
12. [Anti-patterns](#12-anti-patterns)
13. [Nguồn tham khảo](#13-nguồn-tham-khảo)

---

## 1. Tool System là gì?

### Định nghĩa

> **Tool System** = lớp trung gian giữa **model** (sinh ngôn ngữ) và **môi trường** (thực thi), cho phép agent **hành động** với thế giới bên ngoài — đọc file, gọi API, chạy lệnh, tìm kiếm web, debug chương trình.

Nếu context window là "bộ nhớ làm việc" thì tools là "tay và chân" của agent.

### Mô hình cơ bản

```
Model Output → Tool Call (JSON) → Host Executes → Result → Back to Model
```

> Composer 2 (Cursor Research Team, 2026) mô tả rõ: agent nhận task, tạo một **rollout** gồm chuỗi actions `a₁, a₂, ..., aₜ`. Mỗi action = một hoặc nhiều tool calls. Kết quả rollout = trạng thái cuối của môi trường sau khi tất cả tool calls hoàn thành.
> — [arxiv:2603.24477](https://arxiv.org/abs/2603.24477)

### Phép ẩn dụ

```
Agent KHÔNG CÓ tools = kiến trúc sư chỉ vẽ bản vẽ
  → Biết cần gì nhưng không thể xây, không thể đo, không thể kiểm tra
  → Mọi output chỉ là text, không ảnh hưởng gì đến thế giới thật

Agent CÓ tools = kiến trúc sư có đội thợ + thiết bị
  → Vẽ xong → gọi thợ xây (bash) → kiểm tra (test) → sửa (edit_file)
  → Output thực sự thay đổi thế giới: file được tạo, code được chạy, API được gọi
```

### Tool System trong Harness Engineering

Tool System không phải chỉ là "cho model gọi function". Trong bối cảnh harness engineering, nó bao gồm cả hệ sinh thái:

```
Tool System = Tool Definitions + Tool Routing + Tool Execution + Tool Validation
              ↓                  ↓               ↓                ↓
          Model biết tool      Model chọn     Host thực thi    Kiểm tra output
          nào tồn tại         tool phù hợp    tool call        trước khi trả về
```

> NLAHs (Tsinghua, 2026) định nghĩa harness là "the control stack that structures multi-step reasoning, **tool use**, memory, delegation, and stopping beyond any single model call."
> — [arxiv:2603.25723](https://arxiv.org/abs/2603.25723)

---

## 2. Tại sao Tool System là Phase 3.1?

### Mối liên hệ

```
Phase 1: Nền tảng       → Model nhìn thấy gì (system prompt, context, disclosure)
Phase 2: Knowledge       → Model biết gì (memory, RAG, state)
Phase 3.1: Tool System   → Model LÀM ĐƯỢC gì ← BẠN ĐANG Ở ĐÂY
```

Tool System cần Phase 1 (Context) tạo foundation:
- System prompt chứa tool definitions → model biết tools nào available
- Context window management quyết định bao nhiêu tool definitions có thể load

Tool System cần Phase 2 (Knowledge) hỗ trợ:
- Memory lưu lại tool usage patterns → cải thiện tool routing qua thời gian
- RAG cung cấp knowledge context → model biết khi nào cần gọi tool nào
- State management theo dõi tool execution results

Tool System là prerequisite cho:
- Phase 3.2 (MCP): Protocol chuẩn hóa cách expose tools
- Phase 3.3 (Tool Budget): Tối ưu số lượng và chất lượng tools
- Phase 4.1 (Agent Loop): ReAct loop dựa trên tool call results
- Phase 5.1 (Permissions): Kiểm soát tool nào agent được phép gọi

---

## 3. Function Calling — Cơ chế hoạt động

### Luồng thực thi 5 bước

1. **Tool definitions** được đưa vào context (system prompt hoặc API parameter)
2. Model đọc task + tools → quyết định gọi tool nào với tham số gì
3. Model output một **tool call block** (JSON có cấu trúc) thay vì plain text
4. **Host** (harness/application) bắt tool call, thực thi, trả kết quả về
5. Model nhận kết quả → tiếp tục reasoning → gọi tool tiếp hoặc kết thúc

```
[Context: task + tool definitions]
         ↓
    [Model reasons]
         ↓
[Tool call: {"name": "read_file", "parameters": {"path": "src/main.py"}}]
         ↓
    [Host executes]
         ↓
[Tool result: "def main(): ..."]
         ↓
    [Model continues]
```

### Vai trò của Host (Harness)

Điểm quan trọng thường bị bỏ qua: **Host/Harness kiểm soát hoàn toàn việc thực thi tool**. Model chỉ **đề xuất** tool call — host quyết định có thực thi không, thực thi như thế nào, và trả về gì.

```
Model đề xuất:  "Hãy xóa toàn bộ thư mục /home"
Host quyết định: REJECT — không thực thi, trả về error message
                  → Đây là foundation cho Permission System (Phase 5)
```

> AutoHarness (Google, 2026) chứng minh điều này: harness hoạt động như rejection sampler — model đề xuất action, harness kiểm tra tính hợp lệ trước khi thực thi. 78% Gemini-Flash losses trong chess là do illegal moves. Với code-as-harness, 100% illegal moves bị chặn.
> — [arxiv:2603.03329](https://arxiv.org/abs/2603.03329)

---

## 4. Tool Definition — Anatomy & Best Practices

### Cấu trúc chuẩn

Một tool definition gồm 3 phần chính:

| Field | Purpose | Ảnh hưởng đến model |
|-------|---------|---------------------|
| `name` | Identifier ngắn gọn | Model dùng để gọi tool |
| `description` | Giải thích tool làm gì, khi nào dùng | **Quan trọng nhất** — quyết định routing |
| `input_schema` | JSON Schema định nghĩa parameters | Đảm bảo model gọi đúng cú pháp |

### Ví dụ tool definition

```json
{
  "name": "bash",
  "description": "Run a shell command and return stdout/stderr. Use for file operations, running tests, git commands.",
  "input_schema": {
    "type": "object",
    "properties": {
      "command": {
        "type": "string",
        "description": "The shell command to execute"
      },
      "timeout": {
        "type": "integer",
        "description": "Timeout in seconds (default: 30)"
      }
    },
    "required": ["command"]
  }
}
```

### Best Practices cho Tool Descriptions

**Description là routing rule.** Model chọn tool dựa trên description match trước tiên. Viết description kém = tool không bao giờ được gọi hoặc bị gọi sai.

**Nguyên tắc viết:**

- **Rõ ràng về use case**: "Use for X, not Y" — phân biệt khi nào dùng tool này vs tool khác
- **Mô tả side effects**: "This will modify the file in place" (tránh model dùng nhầm)
- **Specify output format**: "Returns JSON with fields: {status, result}"
- **Ngưỡng khi nào nên dùng**: "Use this when you need real-time data; for static config use read_file instead"

### Anti-patterns trong tool description

```json
// BAD: quá mơ hồ — model không biết khi nào dùng
{"description": "Useful tool for doing stuff"}

// BAD: quá dài — tốn tokens, model bị overwhelm
{"description": "This tool is a very powerful utility that can be used in many situations including but not limited to reading files, writing files, and other file operations..."}

// GOOD: súc tích, rõ use case, có boundary
{"description": "Read a file from disk. Returns full content. For large files (>1MB), prefer grep or read with offset."}
```

### Token cost awareness

Tool descriptions tiêu thụ instruction budget — capacity cognitive mà model có để xử lý directives:

| Tool complexity | Tokens per tool |
|---|---|
| Minimal (name + 1-line description) | ~30–50 |
| Typical (3–4 sentence description + 2–3 params) | ~100–200 |
| Heavy (long description + nested schema + examples) | ~300–500 |

> Với 50 heavy tools × 400 tokens = 20,000 tokens chỉ cho tool definitions. Trên context window 32K, đó là 62.5% budget — không chấp nhận được.
> — Anthropic Advanced Tool Use, 2025

---

## 5. Built-in Tools vs Custom Tools

### Built-in tools (platform cung cấp)

| Tool | Platform | Capability |
|------|----------|-----------|
| `computer_use` | Claude | Click, type, screenshot on desktop |
| `web_search` | Claude, GPT | Search the internet |
| `code_interpreter` | GPT-4, Claude | Execute Python in sandbox |
| `file_search` | OpenAI Assistants | Semantic search over uploaded files |

**Đặc điểm:** Không cần định nghĩa, model đã được train để sử dụng. Token cost = 0 cho definitions.

### Custom tools (harness định nghĩa)

```json
{
    "name": "linear_create_issue",
    "description": "Create a new Linear issue. Use when user asks to track a bug or feature.",
    "input_schema": {
        "type": "object",
        "properties": {
            "title": {"type": "string"},
            "description": {"type": "string"},
            "team_id": {"type": "string"},
            "priority": {"type": "integer", "enum": [0, 1, 2, 3, 4]}
        },
        "required": ["title", "team_id"]
    }
}
```

**Đặc điểm:** Cần định nghĩa rõ ràng, model học qua description. Token cost = phụ thuộc vào schema complexity.

### Nguyên tắc chọn

```
Có built-in tool phù hợp?  → Dùng built-in (zero cost, đã được optimize)
Cần structured access?     → Custom tool (JSON schema, type safety)
Chỉ cần CLI command?       → Dùng bash tool (xem thêm Section 11)
```

---

## 6. Tool Calling Patterns

### Pattern 1: Single Sequential Call

Phổ biến nhất — mỗi turn gọi một tool:

```
Reason → Call read_file → See result → Reason → Call edit_file → Done
```

**Khi nào dùng:** Mỗi bước phụ thuộc vào kết quả bước trước.

### Pattern 2: Parallel Tool Calls

Gọi nhiều tools cùng lúc (Claude và GPT đều hỗ trợ):

```
Reason → [read_file("a.py"), read_file("b.py"), bash("git log")] → Merge results
```

> Composer 2 nhấn mạnh parallel calls là dấu hiệu efficiency cao. Training dùng **nonlinear length penalty** để khuyến khích model gộp multiple tool calls vào một bước thay vì gọi sequential không cần thiết.
> — [arxiv:2603.24477](https://arxiv.org/abs/2603.24477)

**Khi nào dùng:** Các tool calls **độc lập** — không phụ thuộc lẫn nhau.

### Pattern 3: Tool Chaining

Output của tool này là input của tool kia:

```
grep("TODO") → ["file.py:42"] → read_file("file.py", offset=40) → edit_file(...)
```

**Khi nào dùng:** Cần explore → drill down → act.

### Pattern 4: Conditional Tool Use

Model tự quyết có cần gọi tool không:

```
Q: "What's 2+2?"        → Model trả lời trực tiếp (không cần tool)
Q: "What's in file.py?" → Phải gọi read_file
```

**Khi nào dùng:** Luôn luôn — model tốt phải biết khi nào KHÔNG cần tool.

### Pattern 5: Rejection Sampling (AutoHarness)

Tool call bị reject và retry:

```
Model proposes action → Harness checks is_legal_action()
  → Legal: execute
  → Illegal: reject → feedback "Move X is invalid because Y" → Model retries
```

> Đây là pattern mới từ AutoHarness (Google, 2026). Harness hoạt động như **learned rejection sampler** — điều kiện reject được học từ environment feedback, không phải hard-coded.
> — [arxiv:2603.03329](https://arxiv.org/abs/2603.03329)

**Khi nào dùng:** Domains có rules nghiêm ngặt (games, compilers, safety-critical systems).

---

## 7. Tool Routing — Model chọn tool nào?

### Cơ chế routing

Model chọn tool dựa trên 3 yếu tố:

1. **Description matching** — task description vs tool description (quan trọng nhất)
2. **Parameter fit** — model có đủ thông tin để điền parameters không
3. **Prior training** — model được train để gọi tools theo patterns nhất định

### Routing Conflict

Xảy ra khi nhiều tools có descriptions overlap:

```
# Tool A: "Search the codebase for code patterns"
# Tool B: "Search files for text patterns"
→ Model bị confused, chọn sai
```

**Giải pháp:** Disambiguate rõ trong description:

```
# Tool A: "Semantic/conceptual search — use for 'find all auth logic'"
# Tool B: "Exact text search (grep) — use for 'find exact string X in files'"
```

### Emergent Routing trong Multi-agent Systems

> DIG to Heal (CMU, 2026) nghiên cứu hệ thống multi-agent **không có** predefined roles hoặc message routing policies. Thay vào đó, sử dụng Dynamic Interaction Graph (DIG) để map emergent collaboration paths. Phát hiện: routing **tự phát** giữa agents có thể hiệu quả hơn predefined routing — nhưng cần observability để phát hiện và sửa failure patterns.
> — [arxiv:2603.00309](https://arxiv.org/abs/2603.00309)

**Insight cho tool routing:** Không nhất thiết phải hard-code routing rules. Với description đủ tốt + model đủ mạnh, routing tự nhiên emerge. Nhưng cần monitoring để phát hiện misrouting.

---

## 8. Domain-Specific Tooling — Bài học từ llvm-autofix

### Tại sao cần domain-specific tools?

General tools (bash, read, edit) đủ cho nhiều tasks, nhưng **không đủ cho domain phức tạp**.

> llvm-autofix (ETH Zurich, 2026) chứng minh: frontier models (GPT-5, Gemini 2.5 Pro) giảm **62% resolution rate** khi chuyển từ SWE-bench (general software) sang llvm-bench (compiler bugs). Nguyên nhân: compiler bugs thiếu descriptive information và đòi hỏi specialized tools mà general agents không có.
> — [arxiv:2603.20075](https://arxiv.org/abs/2603.20075)

### Phân loại tools theo chức năng

llvm-autofix phân chia tools thành 5 categories — mô hình này áp dụng được cho mọi domain:

| Category | Purpose | Ví dụ llvm-autofix | Ví dụ web dev |
|---|---|---|---|
| **Setup & Build** | Chuẩn bị môi trường | Build LLVM với commit cụ thể | `npm install`, `docker compose up` |
| **Reproduce & Cause** | Tái hiện & xác nhận bug | Chạy reproducer, lấy stack trace | `playwright test`, reproduce user flow |
| **Explore & Debug** | Tìm kiếm, inspect | grep/find code, gdb breakpoints | `grep`, `console.log`, browser devtools |
| **Edit & Patch** | Sửa code | Edit LLVM, preview diff, revert | `edit_file`, `git diff`, `git stash` |
| **Test & Validate** | Kiểm tra patch | `opt`, `alive2`, `llvm-lit` | `npm test`, `eslint`, `tsc` |

### Key insight: Agent-friendly interface

> "These tools provide an **agent-friendly interface**, eliminating unnecessary technical details, allowing agents to focus on the core aspects of bug localization and repair."
> — llvm-autofix

**Agent-friendly** có nghĩa là:
- **Ẩn complexity**: Agent không cần biết cách build LLVM — chỉ cần gọi `build(commit, target)`
- **Output có cấu trúc**: Stack trace được clean up, loại bỏ non-interesting frames
- **Feedback loop**: Test results trả về dạng pass/fail + error message, không phải raw log

### Impact: 22% improvement

```
mini-SWE-agent (general)     → Best model: DeepSeek V3.2 = 38% resolution
llvm-autofix-mini (specific) → Best model: GPT 5 = 52% resolution
                                → +22% improvement per model nhờ specialized tools
```

**Bài học:** Khi domain đủ phức tạp, **đầu tư vào domain-specific tools** mang lại ROI cao hơn upgrade model.

---

## 9. Code-as-Harness — LLM tự sinh tool system

### Vấn đề: Hand-coded harness không scale

Truyền thống: engineer viết harness (tool definitions, validation logic, routing rules) bằng tay. Mỗi domain mới → viết lại từ đầu.

### AutoHarness: LLM tự sinh code harness

> AutoHarness (Google, 2026) đề xuất **"code as harness"** — LLM tự viết code harness cho chính nó. Cụ thể: LLM sinh hàm `is_legal_action()` để kiểm tra tính hợp lệ của actions trước khi thực thi. Harness này được tối ưu qua **tree search với Thompson sampling**.
> — [arxiv:2603.03329](https://arxiv.org/abs/2603.03329)

### Cơ chế hoạt động

```
                    ┌──────────────────────────────────────────┐
                    │          Code-as-Harness Loop            │
                    │                                          │
  Environment      │  1. LLM proposes action                  │
  Feedback    ────→ │  2. is_legal_action() checks validity    │
                    │  3. Legal → execute                      │
                    │     Illegal → reject + feedback to LLM   │
                    │  4. Refine harness code via tree search  │
                    └──────────────────────────────────────────┘
```

### 3 chế độ harness (Code-as-Harness)

AutoHarness định nghĩa 3 chế độ vận hành của code harness, mỗi chế độ thể hiện mức độ tự động hóa khác nhau trong mối quan hệ giữa code và LLM. Cả 3 chế độ đều dựa trên kiến trúc dual-function cốt lõi:

- `propose_action()` — sinh ra action (hoặc danh sách actions) cho state hiện tại
- `is_legal_action()` — kiểm tra xem action có hợp lệ trong environment hay không

Hai function này được LLM tự sinh ra thông qua quá trình **tree search + iterative refinement**: LLM đóng vai trò "mutation operator", đề xuất code mới dựa trên feedback từ environment. Thompson sampling được sử dụng để cân bằng giữa exploration (thử logic structures mới) và exploitation (cải thiện harness đang hoạt động).

> **Quy tắc refinement:**
> - Nếu `is_legal_action()` trả về True nhưng action thực sự invalid → refine **cả hai** functions
> - Nếu `is_legal_action()` trả về False và action invalid → chỉ refine `propose_action()`
>
> — AutoHarness, Section 3 Method

| Mode | Mô tả | LLM involvement | Độ phức tạp |
|---|---|---|---|
| **Harness-as-action-filter** | `propose_action()` sinh danh sách legal moves, LLM rank và chọn | LLM chọn từ filtered list (có thể dùng chain-of-thought reasoning) | Trung bình |
| **Harness-as-action-verifier** | LLM sinh action trước, `is_legal_action()` kiểm tra, nếu invalid → lặp lại với prompt mới chứa cảnh báo "illegal action" | LLM đề xuất, bị reject nếu illegal, nhận feedback để thử lại | Cao (rejection sampling loop) |
| **Code-as-policy** | Code sinh action trực tiếp bằng primitive Python functions + standard libraries (numpy...) | Zero LLM calls at runtime | Thấp nhất (no inference cost) |

#### a) Harness-as-action-filter

Trong chế độ này, harness code đóng vai trò **bộ lọc trước** (pre-filter): function `propose_action()` phân tích state hiện tại của environment và sinh ra một danh sách các actions hợp lệ. LLM sau đó nhận danh sách đã được lọc này và sử dụng chain-of-thought reasoning để **rank** và chọn action tối ưu.

```
Environment State → propose_action() → [legal_move_1, legal_move_2, ...] → LLM ranks → Best action
```

**Ưu điểm**: LLM không bao giờ đề xuất illegal action vì nó chỉ chọn từ danh sách đã được validate.

**Nhược điểm**: Yêu cầu `propose_action()` phải có khả năng liệt kê **tất cả** legal moves — điều này có thể rất khó trong environment phức tạp.

#### b) Harness-as-action-verifier (rejection sampler)

Đây là chế độ **chính** mà AutoHarness tập trung nghiên cứu. LLM được gọi trước để sinh action, sau đó harness code kiểm tra tính hợp lệ:

```
LLM proposes action → is_legal_action() checks
  ├── True  → Execute action
  └── False → New prompt with "illegal action" warning → LLM proposes again → ...
```

Bản chất đây là một **learned rejection sampler**: điều kiện reject được học từ environment feedback chứ không phải hardcode bằng tay.

**Ưu điểm**: Kết hợp strategic reasoning của LLM (chọn action tối ưu) với verification chính xác của code (đảm bảo action hợp lệ). Đạt **100% legal action success rate** trên tất cả 145 games trong TextArena.

**Nhược điểm**: Có thể cần nhiều lần gọi LLM nếu action liên tục bị reject.

#### c) Code-as-policy

Chế độ triệt để nhất: toàn bộ policy được implement bằng code thuần (Python + numpy), **không cần gọi LLM tại thời điểm inference**. Code trực tiếp phân tích state và đưa ra action.

```
Environment State → Code policy (Python + numpy) → Action (no LLM call)
```

**Ưu điểm**: Chi phí inference bằng 0, tốc độ cực nhanh, hoàn toàn deterministic.

**Nhược điểm**: Khó áp dụng cho environment phức tạp đòi hỏi strategic reasoning mà code thuần không thể capture.

> **Kết quả nổi bật**: Code-as-policy nhận được **higher average reward** so với cả Gemini-2.5-Pro và GPT-5.2-High trên 16 TextArena 1-player games — chứng minh rằng code thuần có thể vượt qua LLM lớn nhất khi harness được thiết kế tốt.
> — AutoHarness, Section 4.3

#### Quá trình training (harness-as-action-verifier)

Quá trình training để sinh code harness diễn ra như sau:

1. Sử dụng **10 parallel environments**, rollout tối đa 1000 steps
2. Rollout bị terminate khi có illegal move hoặc code execution fails
3. Tối đa **5 failed steps** được sample và đưa cho **Critic** để phân tích lỗi
4. Critic consolidates errors → đưa cho **Refiner** (LLM) để sinh code mới
5. Tree search sử dụng **Thompson sampling** với heuristic weight = 1.0
6. Training kết thúc khi legal action success rate đạt 1.0 hoặc timeout

Trung bình, training kết thúc sau **14.5 tree search iterations**. 19/32 games kết thúc trong ít hơn 10 iterations. Sử dụng **Gemini-2.5-Flash** cho training.

> — [arxiv:2603.03329](https://arxiv.org/abs/2603.03329), Section 3-4

### Kết quả đáng chú ý

```
                      No harness    With harness
Gemini-2.5-Flash:     Lose 78%      Win > Gemini-2.5-Pro
                      (illegal      (0 illegal moves)
                       moves)

Code-as-policy:       -             Higher reward than
                                    GPT-5.2-High trên
                                    16 TextArena games
```

> **"Using a smaller model to synthesize a custom code harness can outperform a much larger model, while also being more cost effective."**
> — AutoHarness, Key Finding

### Liên hệ với Meta-Harness

> Meta-Harness (Stanford, 2026) đưa ý tưởng này lên meta-level: thay vì chỉ sinh harness cho 1 task, Meta-Harness dùng **coding agent** để search over harness code. Agent proposer access toàn bộ filesystem chứa source code, scores, và execution traces của tất cả harness candidates trước đó. Kết quả: +7.7 điểm trên text classification so với state-of-the-art, dùng 4× ít context tokens.
> — [arxiv:2603.28052](https://arxiv.org/abs/2603.28052)

---

## 10. Agent Skill — Tool như expertise on-demand

### Từ static tools đến dynamic skills

Traditional tool system: tất cả tools loaded lúc khởi tạo, cố định suốt session.

Skill-based approach: tools (expertise) được **load on-demand** dựa trên task requirements.

### GEMS: Agent Skill module

> GEMS (Shanghai AI Lab, 2026) giới thiệu **Agent Skill** — "an extensible collection of domain-specific expertise with on-demand loading, allowing the system to effectively handle diverse downstream applications."
> — [arxiv:2603.03212](https://arxiv.org/abs/2603.03212)

### Cơ chế 3-layer

```
Layer 1: Skill Index (metadata)
  → ~100 tokens/skill
  → Tên, mô tả ngắn, trigger conditions
  → LUÔN nằm trong context

Layer 2: Skill Instructions
  → < 5,000 tokens
  → Hướng dẫn chi tiết cách thực hiện task
  → Load khi agent nhận diện cần skill này

Layer 3: Full Tool Schemas
  → Variable size
  → JSON schemas đầy đủ, examples, constraints
  → Load chỉ khi đang execute skill
```

### Lợi ích

- **Token efficiency**: Chỉ load tool definitions khi cần → giảm 85-98% token consumption
- **Scalability**: Thêm skill mới không ảnh hưởng performance của skills hiện có
- **Composability**: Skills có thể combine — ví dụ "code review" skill + "database" skill
- **Progressive disclosure**: Tương tự layered AGENTS.md (xem `03-progressive-disclosure.md`)

### So sánh: Static tools vs Dynamic skills

| Aspect | Static Tools | Dynamic Skills |
|---|---|---|
| Loading | Tất cả lúc khởi tạo | On-demand |
| Token cost | O(n) — tăng tuyến tính theo số tools | O(1) — chỉ index + active skills |
| Scalability | Giảm performance sau 20-25 tools | Scale tới 10,000+ tools |
| Maintenance | Sửa tool = sửa harness | Sửa skill = sửa 1 file |
| Domain coverage | Limited bởi context budget | Unlimited nhờ lazy loading |

### Liên hệ với Synergy

> Synergy (Shanghai Innovation Institute, 2026) mở rộng concept này: agents không chỉ load skills on-demand mà còn **evolve skills** qua experience. Agent có persistent identity với typed memory, notes, agenda, skills, và social relationships. Skills được cải thiện dựa trên "experience-centered learning mechanism that proactively recalls rewarded trajectories at inference time."
> — [arxiv:2603.28428](https://arxiv.org/abs/2603.28428)

---

## 11. Thiết kế Tool System cho Agent

### Nguyên tắc thiết kế (từ research + thực tế production)

```
┌─────────────────────────────────────────────────────────┐
│                  TOOL SYSTEM PRINCIPLES                  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  1. SMALL SET, GENERAL TOOLS                           │
│     "A small set of general tools beats many           │
│      specialized tools" — Composer 2                   │
│                                                         │
│  2. DESCRIPTION IS ROUTING                             │
│     Viết description như viết routing rules.           │
│     Model sẽ route based on description match.        │
│                                                         │
│  3. HOST CONTROLS EXECUTION                            │
│     Model chỉ ĐỀ XUẤT tool call.                     │
│     Harness quyết định có thực thi không.             │
│     → Foundation cho safety (Phase 5)                  │
│                                                         │
│  4. DOMAIN-SPECIFIC TOOLS FOR COMPLEX DOMAINS          │
│     General tools đủ cho 80% tasks.                   │
│     20% còn lại cần domain-specific tooling.          │
│     → +22% improvement (llvm-autofix)                  │
│                                                         │
│  5. CONSIDER CODE-AS-HARNESS                           │
│     LLM có thể tự sinh tool system cho mình.          │
│     Smaller model + self-generated harness             │
│     > larger model without harness (AutoHarness)       │
│                                                         │
│  6. SKILL-BASED OVER STATIC                            │
│     On-demand skill loading thay vì load tất cả.      │
│     Scale 10,000+ tools vs 20-25 limit.               │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Composer 2 Tool Set — Real-World Example

Cursor Composer 2 chỉ dùng **5-6 tools** cho tất cả coding tasks:

| Tool | Purpose |
|------|---------|
| `read_file` | Đọc file, có offset/limit |
| `edit_file` | Sửa file với diff |
| `bash` | Chạy shell commands |
| `grep_search` | Tìm kiếm exact text trong codebase |
| `semantic_search` | Tìm kiếm theo concept/meaning |
| `web_search` | Tìm kiếm trên internet |

> Với chỉ 6 tools này, Composer 2 đạt **61.3 CursorBench score** — vượt qua Claude Opus 4.6 (58.2) và GPT-5.4 (63.9) trên real-world software engineering tasks.
> — [arxiv:2603.24477](https://arxiv.org/abs/2603.24477)

**Bài học**: Tool system design = **quality over quantity**.

### Quy trình thiết kế tool system

```
Step 1: Xác định domain
  → General coding? → 5-6 tools (Composer 2 style)
  → Compiler engineering? → Domain-specific tools (llvm-autofix style)
  → Multimodal generation? → Skill-based (GEMS style)

Step 2: Thiết kế tool definitions
  → Mỗi tool có clear, unambiguous description
  → Avoid overlap giữa tools
  → Token budget: < 200 tokens/tool (typical)

Step 3: Implement host execution
  → Input validation: kiểm tra parameters
  → Permission check: action có được phép không (Phase 5)
  → Timeout: tránh infinite loops
  → Output sanitization: clean up trước khi trả về model

Step 4: Monitor & iterate
  → Log tool usage patterns
  → Identify misrouting (model gọi sai tool)
  → Prune unused tools
  → Add new tools khi domain yêu cầu
```

---

## 12. Anti-patterns

### 12.1 Tool Explosion

```
❌ Tạo 1 tool riêng cho mỗi action nhỏ
   → 50+ tools, model confused, token budget cạn kiệt

✅ Gộp related actions vào 1 tool với sub-commands
   → linear_create, linear_update, linear_close → 1 tool "linear" với action enum
   → 5 tools × 100 tokens = 500 tokens → 1 tool × 150 tokens
```

### 12.2 Description Neglect

```
❌ Viết description qua loa: "A useful tool"
   → Model không biết khi nào dùng, routing sai liên tục

✅ Viết description như routing rule:
   "Exact text search in files. Use for finding specific strings, variable names,
    function calls. For conceptual/semantic search, use finder instead."
```

### 12.3 Ignoring Host Control

```
❌ Để model tự do thực thi mọi tool call không kiểm tra
   → Security risk: model xóa file, gọi API không phép, exfiltrate data

✅ Host validate mọi tool call trước khi thực thi
   → Permission check + input validation + output sanitization
   → "Tool annotations should be considered untrusted" — MCP Spec
```

### 12.4 One-Size-Fits-All

```
❌ Dùng chung 1 tool set cho mọi domain
   → Compiler bugs: -62% performance so với SWE-bench (llvm-autofix)

✅ Đầu tư domain-specific tools khi domain đủ phức tạp
   → Specialized harness: +22% improvement per model
```

### 12.5 Static Loading

```
❌ Load tất cả tools lúc khởi tạo, giữ suốt session
   → 400 tools = ~405,100 tokens → vượt context window

✅ On-demand loading (progressive disclosure)
   → Tool Search: 85% token reduction
   → Skills pattern: scale tới 10,000+ tools
```

### 12.6 No Feedback Loop

```
❌ Tool call fail → model retry cùng cách
   → Lặp vô hạn, waste tokens

✅ Tool call fail → harness cung cấp structured feedback
   → "Move X is invalid because Y. Valid options: A, B, C"
   → Model learn từ feedback, đề xuất action mới (AutoHarness pattern)
```

---

## 13. Nguồn tham khảo

### Core Papers

| Paper / Source | Key Finding |
|---|---|
| Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477) | 5-6 general tools + model-harness co-training → 61.3 CursorBench, vượt Claude Opus 4.6 |
| AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329) | LLM tự sinh code harness via tree search; Flash + harness > Pro; code-as-policy > GPT-5.2-High |
| llvm-autofix [arxiv:2603.20075](https://arxiv.org/abs/2603.20075) | Domain-specific tools: +22% resolution; frontier models -62% trên compiler vs general bugs |
| NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723) | Harness = control stack cho tool use, memory, delegation, stopping |
| GEMS [arxiv:2603.03212](https://arxiv.org/abs/2603.03212) | Agent Skill: on-demand loading domain expertise; 6B model > Nano Banana 2 |
| Synergy [arxiv:2603.28428](https://arxiv.org/abs/2603.28428) | Persistent agent identity + evolving skills + session-native orchestration |
| Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052) | Coding agent search over harness code; +7.7 điểm, 4× ít context tokens |
| DIG to Heal [arxiv:2603.00309](https://arxiv.org/abs/2603.00309) | Dynamic Interaction Graph cho emergent collaboration; failure detection qua topology |

### Thực hành & Docs

| Source | Nội dung |
|---|---|
| [Anthropic — Advanced Tool Use](https://www.anthropic.com/engineering/advanced-tool-use) | Tool Search: 85% token reduction; Opus 4: 49% → 74% accuracy |
| [Anthropic — Writing Tools for Agents](https://docs.anthropic.com/en/docs/build-with-claude/tool-use/overview) | Consolidation, naming, response-shaping best practices |
| [MCP Spec 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25) | Full protocol spec: tools, resources, prompts, elicitations, transports |

---

## Tiếp theo

- **Phase 3.2: MCP** — Model Context Protocol, chuẩn hóa tool integration
- **Phase 3.3: Tool Budget & Optimization** — quản lý token cost, progressive disclosure patterns
- **Phase 4: Control Flow** → `08-control-flow.md` — ReAct pattern, hooks, skills, multi-agent orchestration

---

*Research compiled April 2026 từ: Composer 2 (Cursor Research Team) · AutoHarness (Google DeepMind) · llvm-autofix (ETH Zurich) · NLAHs (Tsinghua) · GEMS (Shanghai AI Lab) · Synergy (Shanghai Innovation Institute) · Meta-Harness (Stanford) · DIG to Heal (CMU) · Anthropic Tool Use Docs · MCP Specification*
