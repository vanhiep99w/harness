# So sánh các paradigm tương tác với AI

> Nguồn: Karpathy, Mitchell Hashimoto, Louis Bouchard, Anthropic, LangChain, Neo4j, 8 Core Harness Papers

---

## Tổng quan nhanh

| Paradigm | Một câu | Ai đặt tên? | Khi nào? |
|----------|---------|-------------|----------|
| **Prompt Engineering** | Viết câu hỏi tốt hơn | Cộng đồng AI | ~2022 |
| **Context Engineering** | Đưa đúng thông tin vào context window | Andrej Karpathy, Philipp Schmid | Mid-2025 |
| **Harness Engineering** | Thiết kế toàn bộ hệ thống bao quanh model | Mitchell Hashimoto | Feb 2026 |

---

## 1. Prompt Engineering — "Hỏi gì"

### Định nghĩa
> Nghệ thuật viết instructions để điều khiển cách LLM diễn giải và trả lời.

### Bao gồm
- System prompt, user prompt
- Few-shot examples
- Chain-of-thought ("think step by step")
- Role-playing ("act as expert")
- Output format constraints

### Ví dụ
```
Bạn là senior Python developer. Viết hàm sort sử dụng quicksort.
Trả lời bằng code block, có docstring và type hints.
```

### Giới hạn
- **Tĩnh** — cùng prompt cho mọi trường hợp
- **Không có memory** — model quên sau mỗi turn
- **Không có tools** — model chỉ sinh text
- **Không kiểm soát hành vi** — model có thể hallucinate
- ⚠️ "Think step by step" giờ **hại** reasoning models (GPT-5, Claude 4.6)
- ⚠️ Prompt dài >3000 tokens → performance giảm

### Vẫn tốt cho
- Summarization, translation, text generation
- Single-turn tasks tự chứa (self-contained)
- Prototype nhanh

---

## 2. Context Engineering — "Biết gì"

### Định nghĩa (Karpathy)
> "The delicate art and science of filling the context window with just the right information for the next step."
>
> LLM = CPU. Context window = RAM. **Bạn = hệ điều hành** quyết định load gì vào RAM.

### Định nghĩa (Philipp Schmid)
> "The discipline of designing dynamic systems that provide the right information and tools, in the right format, at the right time."

### Bao gồm
- **Retrieval** — RAG, knowledge graph, vector search
- **Memory** — short-term (conversation), long-term (CLAUDE.md, notes)
- **Tool definitions** — schema cho function calling
- **Task state** — progress tracking, checkpoints
- **Policies** — rules, constraints, governance
- **Reasoning history** — chain of previous decisions
- **Compression** — summarize/compact khi context quá dài

### Ví dụ
```
Thay vì: "Viết email trả lời khách hàng"
→ System tự động load: lịch sử mua hàng, ticket trước đó,
  policy công ty, inventory hiện tại, tone guidelines
→ AI viết email cá nhân hóa chính xác
```

### Quan hệ với Prompt Engineering
- **Prompt engineering ⊂ Context engineering** (prompt là subset)
- Prompt = cách bạn hỏi. Context = thông tin bạn đưa kèm
- Prompt engineering hoạt động *bên trong* context window
- Context engineering quyết định *cái gì* vào context window

### Giới hạn
- Context lớn hơn ≠ tốt hơn (context rot — model mất focus)
- Không kiểm soát **hành vi runtime** (retry, error handling)
- Không có **safety guardrails** tĩnh
- Không quản lý **control flow** giữa các bước

---

## 3. Harness Engineering — "Vận hành thế nào"

### Định nghĩa (Mitchell Hashimoto, Feb 2026)
> "Every time the agent makes a mistake, don't just hope it does better next time. **Engineer the environment so it can't make that specific mistake the same way again.**"

### Định nghĩa (Meta-Harness paper, Chelsea Finn)
> "Harness = the code that determines what information to store, retrieve, and present to the model."

### Định nghĩa (Louis Bouchard)
> "A harness decides **when** context gets loaded, **which** tools are available, **which** actions are allowed, **how** failures get handled, and **what happens before anything gets called 'done'.**"

### Bao gồm
Context engineering **+ thêm**:
- **Control flow** — ReAct loop, multi-agent orchestration, agent roles
- **Tool orchestration** — permissions, routing, sandboxing
- **Validation & guards** — linters, tests, type checking, action verification
- **Error handling** — retries, fallbacks, circuit breakers
- **Observability** — logging, tracing, metrics (OpenTelemetry)
- **State management** — checkpoints, progress files, git commits
- **CI/CD gates** — automated quality checks before deploy
- **Safety boundaries** — what agent CANNOT do

### Ví dụ
```
AGENTS.md + Skills + Tool definitions + Linters + Tests
+ Git safety rules + Multi-agent handoff + Auto-compact
+ Permission tiers + Retry logic + Eval harness
= Amp / Claude Code / Cursor
```

### Quan hệ với Context Engineering
- **Context engineering ⊂ Harness engineering** (context là một phần)
- Context engineering = input optimization
- Harness engineering = **toàn bộ runtime system**

### Key insight từ Louis Bouchard
> "Context engineering might make sure the model sees the right database schema. Harness engineering is the reason it still has to **run the linter, pass the tests, respect permissions, and save progress** so it doesn't forget the objective three turns later."

---

## 4. Các paradigm khác đáng chú ý

### Vibe Coding (Karpathy, early 2025)
- Viết code bằng cách "nói chuyện" với AI, không cần hiểu sâu
- Mức thấp nhất — chỉ dùng NL, không có structure
- Ngược hoàn toàn với Harness Engineering

### Agent Orchestration (IBM, LangChain)
- Điều phối nhiều AI agents chuyên biệt trong 1 workflow
- Subset của Harness Engineering — focus vào multi-agent coordination

### AI Interaction Strategy (Richard Foster-Fletcher)
- Meta-level: hiểu rằng prompt KHÔNG PHẢI instruction mà là "negotiation with probability"
- Focus vào strategic/organizational level, không phải technical

---

## So sánh toàn diện

```
┌─────────────────────────────────────────────────────┐
│           HARNESS ENGINEERING                       │
│  (toàn bộ system: control flow, safety, CI/CD,     │
│   observability, error handling, permissions)       │
│                                                     │
│   ┌─────────────────────────────────────────────┐   │
│   │       CONTEXT ENGINEERING                   │   │
│   │  (retrieval, memory, tool defs, state,      │   │
│   │   policies, compression, reasoning history) │   │
│   │                                             │   │
│   │   ┌─────────────────────────────────────┐   │   │
│   │   │     PROMPT ENGINEERING              │   │   │
│   │   │  (system prompt, few-shot,          │   │   │
│   │   │   role, format, CoT)                │   │   │
│   │   └─────────────────────────────────────┘   │   │
│   └─────────────────────────────────────────────┘   │
│                                                     │
│   ┌─────────────────────┐                           │
│   │  🧠 LLM (weights)  │                           │
│   └─────────────────────┘                           │
└─────────────────────────────────────────────────────┘
```

| Dimension | Prompt Eng. | Context Eng. | Harness Eng. |
|-----------|:-----------:|:------------:|:------------:|
| **Focus** | Câu hỏi | Thông tin đưa vào | Toàn bộ system |
| **Phép ẩn dụ** | Cách hỏi bác sĩ | Mang đúng hồ sơ bệnh án đến | Xây cả bệnh viện |
| **Tĩnh/Động** | Tĩnh | Động | Động + có structure |
| **Scope** | 1 prompt | Context window | Toàn bộ runtime |
| **Memory** | ❌ | ✅ | ✅ + persistent |
| **Tools** | ❌ | ✅ definitions | ✅ + permissions + routing |
| **Safety** | ❌ | ❌ | ✅ guards, type-check |
| **Error handling** | ❌ | ❌ | ✅ retry, fallback |
| **Observability** | ❌ | ❌ | ✅ logs, traces, metrics |
| **CI/CD** | ❌ | ❌ | ✅ quality gates |
| **Multi-agent** | ❌ | ❌ | ✅ orchestration |
| **Ai cần biết** | Mọi người | AI engineers | System engineers |
| **Ví dụ sản phẩm** | ChatGPT web | RAG app | Amp, Claude Code, Cursor |

---

## Timeline tiến hóa

```
2022          2023          2024          2025          2026
  │             │             │             │             │
  ▼             ▼             ▼             ▼             ▼
Prompt Eng ──────────────────────────────────────────────►
              "think step    few-shot      ⚠️ giảm hiệu
               by step"      CoT            quả dần

                    Context Eng ─────────────────────────►
                      RAG         Karpathy    LangChain
                      Vector DB   định nghĩa  framework

                                        Harness Eng ────►
                                          Hashimoto   Meta-Harness
                                          đặt tên     AutoHarness
                                                      NLAHs
```

---

## Kết luận — Louis Bouchard nói hay nhất

> **"The model is the engine. Context is the fuel. The harness is the rest of the car.**
> Steering, brakes, lane boundaries, maintenance schedule, warning lights, and the fact that the doors shouldn't fall off on the highway.
> **If you only focus on the engine and fuel, you can still build a terrible car."**

Và xu hướng rõ ràng:
- **2022-2024:** Prompt engineering là kỹ năng chính
- **2025:** Context engineering thay thế prompt engineering
- **2026:** Harness engineering trở thành nền tảng — **"The programmer's job is shifting from typing code to designing habitats where agents can do useful work without wrecking everything."**
