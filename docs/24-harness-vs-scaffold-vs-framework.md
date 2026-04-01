# Harness vs Scaffold vs Framework vs SDK — Phân biệt các lớp trừu tượng

> **Phase 8.1** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Meta** — "Hiểu bức tranh lớn"
>
> Nguồn: NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723), Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480), AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329), [LangChain — The Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/), [Martin Fowler — Harness Engineering](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html), [Mitchell Hashimoto — My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey)

---

## Mục lục

1. [Tại sao cần phân biệt?](#1-tại-sao-cần-phân-biệt)
2. [Tại sao Phase 8?](#2-tại-sao-phase-8)
3. [Harness — Toàn bộ môi trường vận hành](#3-harness--toàn-bộ-môi-trường-vận-hành)
4. [Scaffold — Khung cấu trúc của Harness](#4-scaffold--khung-cấu-trúc-của-harness)
5. [Framework — Thư viện xây dựng Harness](#5-framework--thư-viện-xây-dựng-harness)
6. [SDK — API tầng thấp](#6-sdk--api-tầng-thấp)
7. [Quan hệ phân cấp](#7-quan-hệ-phân-cấp)
8. [LangChain/LangGraph — Framework hay Harness?](#8-langchainlanggraph--framework-hay-harness)
9. [Claude Agent SDK — SDK để xây Harness](#9-claude-agent-sdk--sdk-để-xây-harness)
10. [Harness-as-a-Service (HaaS)](#10-harness-as-a-service-haas)
11. [Bảng so sánh tổng hợp](#11-bảng-so-sánh-tổng-hợp)
12. [Anti-patterns](#12-anti-patterns)
13. [Nguồn tham khảo](#13-nguồn-tham-khảo)

---

## 1. Tại sao cần phân biệt?

### Vấn đề thuật ngữ thực tế

Trong cộng đồng AI engineering, 4 thuật ngữ này bị dùng lẫn lộn thường xuyên:

```
"Dùng LangChain để xây harness"
"Scaffold là harness trong OpenAI docs"
"Claude Agent SDK là framework của Anthropic"
"DSPy là prompt optimization framework"
```

Mỗi cách dùng đó **không sai hoàn toàn**, nhưng thiếu chính xác. Sự nhập nhằng này gây ra:

```
NHẬP NHẰNG THUẬT NGỮ → hệ quả thực tế:

❌ "Cài LangChain là có harness"
   → Thực ra: LangChain là framework, chưa phải harness
   → Harness cần thêm: system prompt, hooks, permissions, validation...

❌ "Đổi scaffold thôi, không cần đổi harness"
   → Thực ra: scaffold là cách harness được biểu diễn/thực thi
   → Đổi scaffold = đổi implementation, harness logic không thay đổi

❌ "Dùng OpenAI Agents SDK là đủ"
   → Thực ra: SDK chỉ là tầng API
   → Harness gồm 5 layers; SDK chỉ là một phần nhỏ
```

### Insight cốt lõi từ NLAHs paper (Tsinghua, 2026)

> "In most agent systems, the effective harness is **scattered across controller code, hidden framework defaults, tool adapters, verifier scripts, and runtime-specific assumptions**. As a result, harnesses are difficult to transfer across runtimes, hard to compare fairly, and hard to ablate cleanly."
> — NLAHs [arxiv:2603.25723]

Bởi vì harness logic bị **ẩn** trong framework defaults và controller code, người ta tưởng framework = harness. Hiểu rõ 4 tầng giúp bạn **thiết kế explicitly** thay vì để logic ngầm định.

---

## 2. Tại sao Phase 8?

### Prerequisite chain

```
Phase 1-7: Học và xây dựng TẤT CẢ các components của harness:
  Phase 1: System prompt, context window, progressive disclosure
  Phase 2: Memory, RAG, state management
  Phase 3: Tools, MCP, tool budget
  Phase 4: Agent loop, hooks, skills, multi-agent
  Phase 5: Safety, validation, structural constraints
  Phase 6: Observability, metrics, CI/CD
  Phase 7: Long-running, self-improvement, harness-as-code
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Phase 8.1: Harness vs Scaffold vs Framework vs SDK
           → Nhìn lại TOÀN BỘ những gì đã học,
             phân loại chúng vào đúng tầng trừu tượng
```

### Tại sao Phase 8.1 là "Meta"?

Suốt Phase 1-7, bạn học **từng component** của harness. Phase 8.1 là lần đầu tiên bạn bước ra ngoài và hỏi: **"Những tool/library người ta hay nhắc đến — chúng fit vào đâu trong bức tranh lớn?"**

Câu trả lời sẽ giúp bạn:
- **Lựa chọn đúng tool** cho đúng layer
- **Không bị lock-in** vào một framework khi harness logic có thể migrate
- **Đọc paper mới** mà không bị nhầm lẫn thuật ngữ

---

## 3. Harness — Toàn bộ môi trường vận hành

### Định nghĩa

> **Harness** = toàn bộ hệ thống thiết kế bao quanh LLM, quyết định **khi nào** context được load, **tool nào** có mặt, **hành động nào** được phép, **lỗi được xử lý ra sao**, và **khi nào task được gọi là xong**.

```
coding agent = AI model + harness
```
— HumanLayer

```
HARNESS bao gồm 5 layers:
┌─────────────────────────────────────────────┐
│ 1. CONTEXT ENGINEERING                      │
│    System prompt, RAG, memory, tools defs   │
├─────────────────────────────────────────────┤
│ 2. CONTROL FLOW                             │
│    ReAct loop, multi-agent, hooks, skills   │
├─────────────────────────────────────────────┤
│ 3. TOOLS & PERMISSIONS                      │
│    Tool routing, MCP, sandboxing            │
├─────────────────────────────────────────────┤
│ 4. VALIDATION & SAFETY                      │
│    Linters, type checks, policy gates       │
├─────────────────────────────────────────────┤
│ 5. OBSERVABILITY & CI/CD                    │
│    Logging, metrics, quality gates          │
└─────────────────────────────────────────────┘
          ┌──────────────┐
          │  LLM weights │
          └──────────────┘
```

### Ví dụ harness thực tế

```
Claude Code's harness:
  Context:     CLAUDE.md, AGENTS.md, auto memory in ~/.claude/
  Control:     ReAct loop, hooks (pre/post-tool), skills
  Tools:       Read, Edit, Bash, Glob, Grep — với permission tiers
  Validation:  Confirmation gates (destructive ops), sandbox mode
  Observability: /cost, token tracking, session logging

Cursor's harness:
  Context:     Codebase index, Cursor Rules, incremental indexing
  Control:     Composer 2 agent loop, Tab prediction
  Tools:       Edit, terminal, web search — scoped per project
  Validation:  Diff review, inline edit approval
  Observability: Request logs, model selection

→ Cùng model Claude 3.7 / Claude 4.6, nhưng
  Claude Code harness ≠ Cursor harness
  → Behavior khác nhau hoàn toàn
```

### Harness không phải là prompt

```
❌ Nhầm lẫn phổ biến:
   "Harness = system prompt tốt"

✅ Thực tế:
   System prompt ⊂ Context Engineering ⊂ Harness
   Harness = system prompt + tools + hooks + validation + observability + ...
```

---

## 4. Scaffold — Khung cấu trúc của Harness

### Định nghĩa

> **Scaffold** = structural container/pattern thực thi harness logic — cách harness được biểu diễn và execute, không phải *điều* harness đạt được.

Phân biệt then chốt:
- **Harness** = *cái gì* (what) — mục tiêu và policy
- **Scaffold** = *cách nào* (how) — cấu trúc thực thi

### Scaffold trong VeRO paper

VeRO (arxiv:2602.22480) định nghĩa scaffold là Python class đóng vai trò vừa là container cho tools vừa là executor của LLM completions:

```python
# VeRO scaffold — container + executor
class VeROScaffold:
    """
    Scaffold thực thi harness logic của VeRO:
    - Container cho tools (tied to main abstractions)
    - Executor của LLM completions và tool logic
    """
    def __init__(self, tools, model, hooks):
        self.tools = tools      # harness tool definitions
        self.model = model      # LLM weights
        self.hooks = hooks      # harness hooks

    def run(self, task):
        # Scaffold execute harness loop
        while not done:
            action = self.model.complete(context)
            result = self.tools[action.name](action.args)
            self.hooks.post_tool(action, result)
```

> "Different optimizers may use different tools (e.g., Claude's native tools vs. OpenAI Agents SDK). However, VERO operates below the tool layer, ensuring consistent behavior regardless of interfaces... **hooks ensure consistent behavior across different scaffolds.**"
> — VeRO [arxiv:2602.22480]

→ Harness policy (hooks, behavior) có thể **portable** qua nhiều scaffolds khác nhau.

### Scaffold trong NLAHs

NLAHs paper đề xuất **natural-language scaffold** — harness được biểu diễn bằng ngôn ngữ tự nhiên thay vì code:

```
CODE SCAFFOLD (truyền thống):
  harness/agent_loop.py       → Python class
  hooks/pre_commit.sh         → Shell script
  settings.json               → JSON config
  tools/validation.py         → Python function

NL SCAFFOLD (NLAHs approach):
  AGENTS.md                   → Natural language harness
  SKILL.md files              → Natural language skills
  hooks via Claude Code       → NL-specified deterministic hooks
```

```
NLAHs formalization:
  Harness = {contracts, roles, stage structure, adapters,
             scripts, state semantics, failure taxonomy}

  Scaffold = cách express những components đó:
             code-based (Python, Shell) hoặc
             NL-based (AGENTS.md, SKILL.md)
```

### Scaffold-aware evaluation

> "Differences in scaffolds and harnesses can dominate outcomes even under fixed base models."
> — NLAHs [arxiv:2603.25723], citing Ding et al. 2026

```
Cùng harness policy, khác scaffold:
  Code scaffold:  15% task success rate
  NL scaffold:    47% task success rate
  → Scaffold selection matters independently of harness design
```

---

## 5. Framework — Thư viện xây dựng Harness

### Định nghĩa

> **Framework** = software library/platform cung cấp abstractions tái sử dụng để implement harness components — không phải harness, nhưng là công cụ để xây harness.

### Các framework phổ biến và role của chúng

```
ORCHESTRATION FRAMEWORKS:
  LangChain     → chains, agents, memory, RAG abstractions
  LangGraph     → stateful multi-agent graphs
  AutoGen       → multi-agent conversation patterns
  CrewAI        → role-based agent teams

PROMPT OPTIMIZATION FRAMEWORKS:
  DSPy          → compiled prompts, few-shot optimization
  TextGrad      → gradient-based prompt tuning
  ⚠️ "These restrict modifications to textual context only"
     — VeRO [arxiv:2602.22480]

EVALUATION FRAMEWORKS:
  VeRO          → harness optimization via agent evaluators
  promptfoo     → CI/CD testing for prompts and agents
  RAGAS         → RAG evaluation metrics

TOOL/MCP FRAMEWORKS:
  MCP (Anthropic) → tool protocol standard
  OpenAI Agents   → tool interface specification
```

### Framework vs Harness — Ranh giới rõ ràng

```
FRAMEWORK (LangChain provides):
  AgentExecutor class
  Tool interface
  Memory abstractions (BufferMemory, VectorStoreMemory)
  Chain composition (LLMChain, SequentialChain)

HARNESS (bạn phải build thêm):
  Quyết định WHICH tools để expose (Tool Budget)
  Viết system prompt / AGENTS.md (Context Engineering)
  Configure hooks cho validation (Hooks)
  Define permission tiers (Permissions)
  Set up CI gates (Observability)
  Implement safety guardrails (Validation)
```

```
Tương tự trong software engineering:
  Framework = React (cung cấp component model, rendering)
  Application = Airbnb.com (bạn xây trên React)

  Framework = LangChain (cung cấp agent abstractions)
  Harness = Agent harness cụ thể của bạn
```

### Vì sao LangChain → Top 5 TerminalBench mà không đổi model?

```
LangChain (blog, 2026):
  Từ outside Top 30 → Top 5 TerminalBench 2.0

Họ KHÔNG:
  ❌ Đổi model (vẫn dùng cùng LLM)
  ❌ Fine-tune weights

Họ CÓ (tức là engineering harness):
  ✅ Redesign system prompt (Context Engineering)
  ✅ Optimize tool selection — bỏ bớt tools thừa
  ✅ Thêm validation hooks
  ✅ Tune agent loop behavior
  ✅ Improve context management

→ Framework (LangChain) là nơi họ triển khai những thay đổi đó,
  nhưng những thay đổi bản thân = harness engineering
```

---

## 6. SDK — API tầng thấp

### Định nghĩa

> **SDK** (Software Development Kit) = concrete APIs và developer tools để gọi trong code — tầng thấp nhất, cung cấp raw interfaces để frameworks và harnesses xây dựng trên.

### Các SDK quan trọng trong harness ecosystem

```
MODEL SDKs:
  anthropic Python SDK    → client.messages.create(...)
  openai Python SDK       → client.chat.completions.create(...)

AGENT SDKs:
  Claude Agent SDK        → session management, file checkpointing,
                            resume/fork operations, sub-agent spawning
  OpenAI Agents SDK       → agent loops, handoffs, tool use

PROTOCOL SDKs:
  MCP SDK                 → tool server definition, capability negotiation
  OpenTelemetry SDK       → instrumentation for logging/tracing

INFRASTRUCTURE SDKs:
  LangSmith SDK           → tracing và evaluation integration
  Weights & Biases SDK    → experiment tracking
```

### SDK trong VeRO

VeRO paper mô tả search space của harness:

```python
# VeRO search space definition
A_r = {
    "permitted_models": ["claude-opus-4-6", "claude-sonnet-4-6"],
    "allowed_apis": ["anthropic", "openai"],
    "sdk_requirements": ["anthropic>=0.40", "openai>=1.0"],
    "file_access": ["read", "write"],
    "max_tokens": 200000,
}
# r = constraints on which SDK calls are valid
# Harness optimization searches WITHIN this space
```

### SDK vs Framework vs Harness (concrete example)

```python
# TẦNG SDK — raw API call
import anthropic
client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "hello"}]
)

# TẦNG FRAMEWORK — LangChain abstractions (dùng SDK bên dưới)
from langchain_anthropic import ChatAnthropic
from langchain.agents import AgentExecutor, create_react_agent
llm = ChatAnthropic(model="claude-opus-4-6")
agent = create_react_agent(llm, tools, prompt)
executor = AgentExecutor(agent=agent, tools=tools)

# TẦNG HARNESS — bạn define policies, constraints, hooks
class MyHarness:
    def __init__(self):
        self.executor = executor      # framework
        self.tools = [read, bash]     # chỉ 2 tools (Tool Budget)
        self.hooks = ValidationHook() # hook layer
        self.prompt = load_agents_md()# context layer

    def run(self, task):
        # Harness orchestrates: validate → execute → verify
        if self.hooks.pre_validate(task):
            result = self.executor.invoke({"input": task})
            return self.hooks.post_validate(result)
```

---

## 7. Quan hệ phân cấp

### Stack từ thấp đến cao

```
┌──────────────────────────────────────────────────────────┐
│                    HARNESS (your design)                 │
│  ┌────────────────────────────────────────────────────┐  │
│  │            SCAFFOLD (structural pattern)           │  │
│  │  ┌──────────────────────────────────────────────┐  │  │
│  │  │         FRAMEWORK (library/platform)         │  │  │
│  │  │  ┌────────────────────────────────────────┐  │  │  │
│  │  │  │           SDK (raw APIs)               │  │  │  │
│  │  │  │  ┌──────────────────────────────────┐  │  │  │  │
│  │  │  │  │       LLM WEIGHTS               │  │  │  │  │
│  │  │  │  └──────────────────────────────────┘  │  │  │  │
│  │  │  └────────────────────────────────────────┘  │  │  │
│  │  └──────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

### Quan hệ cụ thể

```
HARNESS (bao quanh tất cả):
  Quyết định WHAT to achieve:
    - Safety guarantees
    - Task success criteria
    - Context management policy
    - Multi-agent coordination strategy

  SCAFFOLD (implements harness):
    Quyết định HOW harness logic is structured:
      - Code-based (Python class, shell scripts)
      - NL-based (AGENTS.md, SKILL.md files)
      - Hybrid (AGENTS.md + hooks code)

    FRAMEWORK (used by scaffold):
      Cung cấp reusable abstractions:
        - LangChain, LangGraph, AutoGen
        - DSPy, TextGrad (limited: text only)
        - VeRO (evaluation + optimization)

      SDK (used by framework):
        Raw API calls:
          - anthropic Python SDK
          - Claude Agent SDK
          - MCP SDK, OpenTelemetry SDK
```

### Phép ẩn dụ: xây nhà

```
LLM weights   = đất (foundation, given)
SDK           = gạch + xi măng (raw materials)
Framework     = bản vẽ + công cụ tiêu chuẩn (design patterns)
Scaffold      = khung xây dựng (construction scaffold)
Harness       = ngôi nhà hoàn chỉnh + hệ thống điện nước + hàng rào bảo vệ

❌ "Cài LangChain là có harness" = "Mua gạch là có nhà"
✅ "Dùng LangChain để xây harness" = "Dùng gạch để xây nhà"
```

---

## 8. LangChain/LangGraph — Framework hay Harness?

### Câu trả lời ngắn

```
LangChain = FRAMEWORK (thư viện xây dựng harness)
LangGraph  = FRAMEWORK (stateful orchestration framework)
Không phải Harness — mà là công cụ để implement Harness
```

### LangChain cung cấp gì (framework layer)

```
Agents & Chains:
  AgentExecutor          → orchestration container
  ReAct agent template   → default loop pattern
  SequentialChain        → compose steps

Memory abstractions:
  ConversationBufferMemory    → short-term
  VectorStoreRetrieverMemory  → long-term via vector DB

Tool interfaces:
  BaseTool class         → standard tool definition
  ToolNode               → LangGraph node wrapping tools

RAG utilities:
  DocumentLoader, TextSplitter
  VectorStore integrations (Chroma, Pinecone, etc.)
  RetrievalQA chain
```

### Bạn phải tự build phần Harness

```
Phần LangChain KHÔNG làm cho bạn:
  ❌ Không define tool budget (bạn phải chọn ≤ 10 tools)
  ❌ Không viết system prompt / AGENTS.md
  ❌ Không set up permission tiers
  ❌ Không configure validation hooks
  ❌ Không implement safety guardrails
  ❌ Không set up CI/CD quality gates
  ❌ Không manage context rot / compaction

→ Tất cả những phần đó = YOUR HARNESS
  LangChain chỉ là framework để implement chúng
```

### LangGraph — Harness cho multi-agent?

```
LangGraph cung cấp (framework):
  StateGraph                  → stateful DAG execution
  Nodes (agent, tool, human)  → graph nodes
  Edges (conditional)         → routing logic
  Checkpointing               → state persistence

LangGraph KHÔNG phải là multi-agent harness vì:
  ❌ Chưa có agent roles definition
  ❌ Chưa có handoff protocols
  ❌ Chưa có failure recovery strategy
  ❌ Chưa có observability setup

→ LangGraph là framework bạn dùng để implement
  multi-agent harness (Phase 4.4 patterns)
```

---

## 9. Claude Agent SDK — SDK để xây Harness

### Claude Agent SDK là gì

```
Claude Agent SDK = Anthropic's SDK cung cấp:
  Session management:
    - Create, resume, fork sessions
    - File-based state persistence
    - Checkpoint & resume protocol

  Sub-agent operations:
    - spawn_subagent(task, context)
    - await_result(agent_id)
    - merge_state(parent, child)

  Context management:
    - Compaction triggers
    - Context handoff between sessions
    - Memory file management
```

### SDK không phải Harness

```
WHAT SDK DOES:
  client = AnthropicAgent()
  session = client.create_session(model="claude-opus-4-6")
  result = session.run("Fix the bug in auth.py")

WHAT YOUR HARNESS MUST ADD:
  class BugFixHarness:
      def run(self, bug_report):
          # Context Engineering
          context = self.load_codebase_index(bug_report.repo)
          relevant_files = self.rag_retrieve(bug_report.description)

          # Tool Budget
          session = sdk.create_session(tools=["Read", "Edit", "Bash"])  # 3 only

          # Safety
          session.set_permissions(write_paths=["src/"], deny_paths=["secrets/"])

          # Hooks
          session.add_hook("pre_bash", self.validate_command)
          session.add_hook("post_edit", self.run_type_check)

          # Validation
          result = session.run(self.build_prompt(context, relevant_files))
          if not self.verify_fix(result):
              return self.retry_with_feedback(result)
          return result
```

SDK cung cấp `session.run()`. Harness là **tất cả code bao quanh** lời gọi SDK đó.

### Vị trí trong ecosystem

```
Claude Agent SDK (Anthropic)
  ↓ used by
LangChain, LangGraph, AutoGen, hoặc custom scaffold
  ↓ used by
Your harness implementation
  ↓ runs
Specific tasks (bug fix, code review, deployment...)
```

---

## 10. Harness-as-a-Service (HaaS)

### Khái niệm

> **Harness-as-a-Service (HaaS)** = mô hình cung cấp harness như managed service — thay vì mỗi team tự build harness từ đầu, dùng shared harness infrastructure được host và maintain bởi provider.

### Từ HaaS concept đến thực tế hiện tại

```
HIỆN TẠI (2026):
  Sản phẩm                 Model         Harness Provider
  ────────────────────────────────────────────────────
  Claude Code           Claude 4.6    Anthropic (HaaS)
  Cursor (Composer 2)   Claude 3.7    Cursor Research (HaaS)
  GitHub Copilot        GPT-4o        Microsoft/GitHub (HaaS)
  Amp (Sourcegraph)     Claude 4.6    Sourcegraph (HaaS)
  Codex CLI             GPT-4.1       OpenAI (HaaS)

→ Mỗi sản phẩm = model + managed harness
  Người dùng dùng HARNESS, không tự build
```

### HaaS trong tương lai

```
CONCEPT EVOLUTION:

Harness Marketplace:
  → Developer publish harness configs (như npm publish)
  → Team pull harness cho specific domains
  → Example: "langchain/coding-harness@2.1.0"
  → Tương tự: ClawHub skills registry (Phase 4.3)

Harness Composition:
  → Mix harnesses từ nhiều providers
  → Safety harness (Anthropic) + Observability (Datadog) +
    Domain skills (community) = Custom composite harness
  → Portability: harness runs on Claude, GPT, Gemini

Harness Versioning:
  → Semantic versioning cho harness configs
  → Automated compatibility checks
  → Migration guides khi model API changes
```

### NLAHs: harness như portable artifact

NLAHs paper (2026) là bước đầu tiên hướng tới HaaS — formalizing harness thành first-class exportable object:

```
NLAHs harness representation:
{
  "contracts": "...validate output before returning...",
  "roles": {"orchestrator": "...", "generator": "..."},
  "stage_structure": ["plan", "generate", "verify"],
  "adapters": {"claude": "...", "gpt4": "..."},
  "scripts": {"on_failure": "...retry with feedback..."},
  "state_semantics": "checkpoint every 5 steps",
  "failure_taxonomy": {"timeout": "...", "invalid": "..."}
}
```

→ Harness này có thể được **exported, shared, và run** trên bất kỳ LLM nào có adapter phù hợp — đây là tiền thân của HaaS.

---

## 11. Bảng so sánh tổng hợp

| Chiều | Harness | Scaffold | Framework | SDK |
|-------|---------|----------|-----------|-----|
| **Là gì?** | Toàn bộ môi trường runtime cho agent | Structural container/pattern thực thi harness | Thư viện/platform cung cấp abstractions | Raw APIs và developer tools |
| **Câu hỏi** | "System vận hành ra sao?" | "Harness được biểu diễn/thực thi thế nào?" | "Abstractions nào giúp build harness?" | "APIs nào để gọi LLM/tools?" |
| **Level** | System architecture | Design pattern / representation | Software library | Low-level interface |
| **Scope** | Toàn bộ runtime behavior (5 layers) | Implementation structure | Reusable components | Code-level API calls |
| **Ví dụ** | Claude Code's harness, Cursor's harness | VeRO Python scaffold, NLAHs NL scaffold | LangChain, LangGraph, DSPy | anthropic SDK, Claude Agent SDK |
| **Ai build?** | Your team | Your team (hoặc framework tạo default) | Framework authors (LangChain, Anthropic) | Platform (Anthropic, OpenAI) |
| **Portability** | Specific to use case | Có thể migrate scaffold (code ↔ NL) | Used across projects và domains | Vendor-specific |
| **Implicit?** | Thường bị **ẩn** trong framework defaults | Có thể explicit (NLAHs) hoặc implicit | Well-defined public interface | Explicit versioned APIs |
| **Citations** | Hashimoto 2026, Fowler, Bouchard | NLAHs 2026, VeRO 2026 | LangChain docs, AutoGen | Anthropic docs, OpenAI docs |

### Decision matrix: dùng cái nào khi nào?

```
Bạn đang...                           → Dùng tầng nào

Gọi API Anthropic lần đầu             → SDK
Cần agent loop, tool use cơ bản       → Framework (LangChain)
Cần multi-agent stateful workflow     → Framework (LangGraph)
Cần prompt optimization tự động       → Framework (DSPy)
Cần set up safety, permissions, hooks → Build Harness layer
Cần share harness qua projects        → Scaffold + version control
Cần harness portable qua LLMs        → NL Scaffold (NLAHs approach)
Cần managed harness, không tự build  → HaaS (Claude Code, Cursor)
```

---

## 12. Anti-patterns

### Anti-pattern 1: Framework = Harness

```
❌ "Cài LangChain xong, harness của tôi đã done"

Dấu hiệu:
  - Không có explicit system prompt / AGENTS.md
  - Không có hook nào (validation, safety)
  - Expose tất cả tools mà LangChain tích hợp (50+ tools)
  - Không có permission tiers
  - Không có CI/CD testing cho agent behavior

Hậu quả:
  - Agent có thể gọi bất kỳ tool nào
  - Không có validation gate
  - Performance kém (too many tools → accuracy degradation)
  - Không biết tại sao agent fail
```

### Anti-pattern 2: SDK = Harness

```
❌ "Dùng Claude Agent SDK là đủ để có production harness"

Dấu hiệu:
  - Chỉ có session.run(prompt) + không có gì khác
  - Không configure permissions
  - Không add hooks
  - Không track token usage / cost

Hậu quả:
  - Agent làm gì cũng được (không có guardrails)
  - Không biết cost cho đến khi hóa đơn đến
  - Không thể debug khi fail
```

### Anti-pattern 3: Scaffold = Harness

```
❌ "Đổi sang NL scaffold (AGENTS.md) là xong harness"

Dấu hiệu:
  - Có AGENTS.md nhưng không có hooks (deterministic enforcement)
  - Scaffold không bao giờ được test
  - AGENTS.md dài 800+ dòng không ai đọc

Hậu quả:
  - Agent đọc instructions nhưng có thể ignore
  - Không có "guaranteed execution" (hooks cần code)
  - Instruction budget overflow → agent kém đi
```

### Anti-pattern 4: Harness lock-in vào framework

```
❌ Viết harness logic trực tiếp trong LangChain internals

Dấu hiệu:
  - Override LangChain private methods
  - Harness logic phụ thuộc vào LangChain version cụ thể
  - Không thể chạy harness test mà không có LangChain

Hậu quả:
  - LangChain update → harness break
  - Không thể migrate sang AutoGen khi cần
  - Harness không portable

Giải pháp:
  - Tách harness logic (policy) ra khỏi scaffold implementation
  - Scaffold = implementation detail, có thể swap
  - Harness = stable, tested, independent of framework version
```

### Anti-pattern 5: Không biết mình đang ở tầng nào

```
❌ Debugging "harness không work" nhưng thực ra là:
   - SDK version incompatibility (tầng SDK)
   - Framework bug trong tool routing (tầng Framework)
   - Scaffold không execute hook đúng (tầng Scaffold)
   - Harness policy mâu thuẫn nhau (tầng Harness)

Giải pháp:
  Khi debug, luôn xác định:
  "Vấn đề này ở tầng nào?"
  → SDK → check version, API signature
  → Framework → check framework docs/issues
  → Scaffold → check container logic, hook wiring
  → Harness → check policy design, intent
```

---

## 13. Nguồn tham khảo

| Nguồn | Contribution |
|-------|-------------|
| [NLAHs — arxiv:2603.25723](https://arxiv.org/abs/2603.25723) | Harness vs scaffold phân biệt chính thức; harness như first-class portable artifact; NL scaffold formalization |
| [Meta-Harness — arxiv:2603.28052](https://arxiv.org/abs/2603.28052) | Harness definition: "code that determines what information to store, retrieve, present" |
| [VeRO — arxiv:2602.22480](https://arxiv.org/abs/2602.22480) | Scaffold implementation (Python class); framework-agnostic harness optimization; SDK trong search space |
| [AutoHarness — arxiv:2603.03329](https://arxiv.org/abs/2603.03329) | Harness synthesis; Flash + harness > Pro; code scaffold generation |
| [LangChain Blog](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) | Framework layer; 6 levers của harness; Top 30 → Top 5 without model change |
| [Martin Fowler](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html) | "Tooling and practices to keep AI agents in check"; 5-month harness investment |
| [Mitchell Hashimoto](https://mitchellh.com/writing/my-ai-adoption-journey) | "Harness engineering" term; engineer the environment so mistakes can't recur |
| [HumanLayer](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents) | `coding agent = AI model + harness` formula |
| [Louis Bouchard](https://www.louisbouchard.ai/) | Harness metaphor: "engine + rest of the car" |
