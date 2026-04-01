# Harness-as-Code — Harness là Software, không phải Config

> **Phase 7.3** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Advanced Patterns** — "Harness cho long-running agents"
>
> Nguồn: [Anthropic — Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps), [OpenAI — Harness engineering](https://openai.com/index/harness-engineering/), VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480), Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723), [Mitchell Hashimoto — My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey), [Martin Fowler — Harness Engineering](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)

---

## Mục lục

1. [Harness-as-Code là gì?](#1-harness-as-code-là-gì)
2. [Tại sao Harness-as-Code là Phase 7?](#2-tại-sao-harness-as-code-là-phase-7)
3. [Version Control cho Harness](#3-version-control-cho-harness)
4. [Harness Debt — Khi Harness Trở Thành Gánh Nặng](#4-harness-debt--khi-harness-trở-thành-gánh-nặng)
5. [Iterative Simplification — Bỏ Components khi Model Improve](#5-iterative-simplification--bỏ-components-khi-model-improve)
6. [Harness Testing — Test Harness như Test Software](#6-harness-testing--test-harness-như-test-software)
7. [VeRO — Evaluation Harness cho Harness Optimization](#7-vero--evaluation-harness-cho-harness-optimization)
8. [Thiết kế Harness như một Software Project](#8-thiết-kế-harness-như-một-software-project)
9. [Anti-patterns](#9-anti-patterns)
10. [Nguồn tham khảo](#10-nguồn-tham-khảo)

---

## 1. Harness-as-Code là gì?

### Định nghĩa

> **Harness-as-Code** = đối xử với harness như software: version control, testing, code review, refactoring, dependency management — chứ không phải config file hay "prompt collection" tùy tiện.

Harness bao gồm nhiều loại artifact:

```
HARNESS ARTIFACTS:
  Code:
    hooks/pre-commit.sh         → shell script
    tools/validation.py         → Python function
    harness/agent_loop.py       → orchestration logic
    scripts/garbage_collect.py  → maintenance agent

  Configuration:
    settings.json               → hook config, permissions
    .mcp.json                   → MCP server definitions

  Natural Language:
    AGENTS.md                   → global instructions
    skills/code-review/SKILL.md → domain expertise
    docs/architecture.md        → semantic context

  Infrastructure:
    pyproject.toml / uv.lock    → dependency pinning
    .github/workflows/          → CI/CD for harness itself
```

Tất cả đều là **code** — phải được version-controlled, tested, reviewed.

### Tại sao quan trọng?

```
Harness KHÔNG có version control:
  Thứ 2: "Tại sao agent đột nhiên fail?"
  Không ai biết AGENTS.md đã thay đổi gì từ tuần trước

Harness CÓ version control:
  git log --oneline AGENTS.md
  → 3d2a1f9 skill: learned deploy checklist from prod failure
  → 7bc4e2a fix: remove obsolete context reset trigger
  → 1a5d8f0 feat: add assertion bypass detection hook
  Ngay lập tức biết: thay đổi 3d2a1f9 gây ra behavior change
```

> Martin Fowler: *"That this team worked on their harness for 5 months shows this isn't something you can jump into for quick results."*
> — [martinfowler.com](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)

---

## 2. Tại sao Harness-as-Code là Phase 7?

### Prerequisite chain

```
Phase 1-6:  Xây dựng các components của harness
            (system prompt, tools, hooks, skills, memory, safety...)
Phase 7.1:  Long-running agents → harness đủ phức tạp để cần quản lý
Phase 7.2:  Self-improvement → harness tự thay đổi → cần version control
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Phase 7.3:  Harness-as-Code → QUẢN LÝ complexity đã accumulated
```

### Harness complexity tích lũy theo thời gian

```
Tuần 1:   AGENTS.md = 50 dòng, 1 hook, 3 tools
Tháng 1:  AGENTS.md = 200 dòng, 5 hooks, 12 tools, 8 skills
Tháng 6:  AGENTS.md = 800 dòng, 15 hooks, 30 tools, 25 skills
          → Không ai nhớ tại sao từng component tồn tại
          → Không có tests → sợ xóa bất kỳ thứ gì
          → Harness itself có bugs
          → "Harness Debt"
```

Phase 7.3 là thời điểm nhận ra: **harness cần software engineering practices**, không chỉ là "file mình chỉnh cho agent".

---

## 3. Version Control cho Harness

### Git là nguồn sự thật

> VeRO (2026): "All modifications to the target agent must be captured as discrete snapshots (e.g., Git commits), yielding the sequence A₀, A₁, ..., Aₜ. This enables rollback, diff inspection, and trajectory analysis."
> — [arxiv:2602.22480](https://arxiv.org/abs/2602.22480)

```
Mọi thay đổi harness = 1 commit:
  → Ai thay đổi gì, khi nào, tại sao
  → Rollback khi harness change gây regression
  → Diff để hiểu behavior change
  → Trajectory: harness đã evolve như thế nào
```

### VeRO Auto-commit Pattern

VeRO đưa versioning thành **infrastructure-level guarantee**:

```
┌─────────────────────────────────────────────────────────────────┐
│  VeRO Git Worktree Pattern                                       │
│                                                                  │
│  Optimizer (agent) edits harness files                          │
│       ↓                                                         │
│  Auto-commit hook fires (transparent to optimizer)              │
│       ↓                                                         │
│  Immutable snapshot created                                     │
│       ↓                                                         │
│  GitControl tool: rollback / diff / inspect history             │
│                                                                  │
│  Key: Optimizer không cần nhớ commit — hook đảm bảo             │
│  "file modifications trigger auto-commits"                       │
└─────────────────────────────────────────────────────────────────┘
```

### Branch strategy cho harness

```
main                    → stable harness (requires review + CI pass)
│
├── harness/feat-*      → new feature (new hook, new skill)
├── harness/fix-*       → bug fix trong harness code
├── harness/simplify-*  → remove components sau khi model improve
├── harness/auto-*      → meta-harness proposals (7.2)
└── harness/learn-*     → incremental updates từ self-improvement (7.2)

Merge policy:
  auto-* và learn-* → require human review trước khi vào main
  feat-* và fix-*   → require CI pass (harness tests)
  simplify-*        → require regression test chứng minh safe to remove
```

### Commit message convention

```bash
# Format: <type>(harness): <what changed> — <why>

feat(harness): add assertion bypass detection hook
  Why: agent modified test assertions instead of fixing bug (caught 3x)
  Files: hooks/pre-commit.sh, settings.json

fix(harness): reduce AGENTS.md from 800 to 200 lines
  Why: instruction budget exceeded, agent performance degraded
  Removed: 3 obsolete sections (context-reset rules now in hook)

simplify(harness): remove custom compaction logic
  Why: claude-sonnet-4-6 handles long context better, no longer needed
  Evidence: A/B test, 50 tasks, no performance difference without it

learn(skill): update deploy checklist from prod incident
  Why: .env mismatch caused prod outage 2026-03-15
  Source: post-task reflection, task deploy-auth-service
```

### Dependency management

```toml
# pyproject.toml — harness dependencies phải được pinned

[project]
name = "my-harness"
requires-python = ">=3.12"
dependencies = [
    "anthropic>=0.50.0,<0.51",   # pin major version
    "claude-agent-sdk>=1.2.0",
    "pydantic>=2.0",
]

# uv.lock → pin EXACT versions, commit vào git
# → Harness behavior reproducible trên mọi machine
# → "any commit can be re-evaluated consistently" (VeRO)
```

---

## 4. Harness Debt — Khi Harness Trở Thành Gánh Nặng

### Định nghĩa

> **Harness Debt** = complexity tích lũy trong harness khi:
> - Components được thêm vào để fix specific failures nhưng không bao giờ bị xóa
> - Assumptions về model capabilities không được review khi model improve
> - Harness phình to đến mức chính nó có bugs

### Nguồn gốc của Harness Debt

```
1. DEFENSIVE ACCUMULATION
   Mỗi lần agent fail → thêm component vào harness
   → Không bao giờ xóa sau khi agent learn
   → Ví dụ: "Add retry logic" → model improve → retry logic hiện
     gây double-execution bugs

2. ASSUMPTION CALCIFICATION
   "Model không làm được X → viết hook để handle X"
   → Model upgrade → model làm được X rồi
   → Nhưng hook vẫn còn → conflict / redundancy / overhead

3. CONTEXT BUDGET CREEP
   Mỗi tuần thêm vài dòng vào AGENTS.md
   → Sau 6 tháng: 800 dòng → instruction budget bị ăn hết
   → Agent performance degraded vì too many instructions
   (Xem Phase 3.3: Too many tools = bad)

4. INTERDEPENDENCY WEB
   Hook A assumptions → Tool B behavior → Memory C format
   → Không ai hiểu toàn bộ
   → Sợ đổi bất cứ thứ gì
```

### Dấu hiệu Harness Debt

```
□ AGENTS.md > 500 dòng và không ai đọc hết
□ Có hooks "just in case" mà không ai nhớ tại sao
□ Tools list > 20 items, agent thường bỏ qua nhiều tool
□ Skills/instructions mô tả behavior model đã làm được mặc định
□ Thêm component mới sợ "break something" → không dám xóa cũ
□ Harness bugs: hook chạy sai lúc, skill conflict với AGENTS.md
□ Agent performance kém hơn harness đơn giản hơn của team khác
```

### Harness Debt vs Software Technical Debt

| | Software Tech Debt | Harness Debt |
|---|---|---|
| **Nguồn** | Shortcuts, legacy code | Defensive accumulation, stale assumptions |
| **Phát hiện** | Code smell, test failures | Agent performance degradation |
| **Đặc điểm** | Code ít thay đổi | Target (model) cải thiện liên tục |
| **Giải pháp** | Refactoring | Iterative simplification + assumption audit |
| **Unique challenge** | — | Assumptions expire khi model improve |

> Anthropic: **"Every harness component encodes an assumption about what the model can't do"** — stress-test những assumptions đó khi model improve.

---

## 5. Iterative Simplification — Bỏ Components khi Model Improve

### Nguyên tắc cốt lõi

> Anthropic: **"Find the simplest solution possible, and only increase complexity when needed."**
> — [Anthropic Engineering Blog](https://www.anthropic.com/engineering/harness-design-long-running-apps)

```
Harness component chỉ tồn tại khi:
  1. Nó giải quyết vấn đề đang xảy ra
  2. Model không tự xử lý được vấn đề đó
  3. Chi phí (token budget, complexity, maintenance) justify benefit

Nếu model improve → điều kiện 2 thay đổi → component có thể xóa
```

### Audit cycle

```
┌─────────────────────────────────────────────────────────────────┐
│              HARNESS SIMPLIFICATION CYCLE                        │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  1. INVENTORY: List mọi harness component                 │   │
│  │     → Hook X: "prevents illegal moves in chess game"     │   │
│  │     → Skill Y: "explains how to handle pagination"       │   │
│  │     → AGENTS.md section Z: "always verify .env before   │   │
│  │       deploy"                                            │   │
│  └──────────────────────────┬─────────────────────────────┘   │
│                              ↓                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  2. ASSUMPTION AUDIT: Assumption vẫn còn đúng?           │   │
│  │     → "Model không tự nhận illegal moves" — còn đúng?   │   │
│  │     → Run A/B test: có hook vs không có hook             │   │
│  └──────────────────────────┬─────────────────────────────┘   │
│                              ↓                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  3. EVIDENCE-BASED REMOVAL                               │   │
│  │     → Assumption vẫn đúng → KEEP                        │   │
│  │     → Assumption sai → A/B test xác nhận → REMOVE       │   │
│  │     → Create harness/simplify-* branch                  │   │
│  └──────────────────────────┬─────────────────────────────┘   │
│                              ↓                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  4. VERIFY: Regression tests sau removal                 │   │
│  │     → 50 tasks, compare performance with/without        │   │
│  │     → Merge nếu no regression                           │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### Ví dụ thực tế: Context Anxiety Hook

```
Situation (early 2025):
  Claude 3 có context anxiety → vội kết thúc task khi context gần full
  → Thêm hook: "Mỗi khi context > 80% → force context reset"
  → Hoạt động tốt

Model upgrade (early 2026):
  Claude Sonnet 4.6 handle long context tốt hơn nhiều
  → Context anxiety ít hơn đáng kể

Simplification audit:
  A/B test: 100 long tasks, với hook vs không hook
  Kết quả: no significant difference (p > 0.05)
  → REMOVE hook

Impact:
  → Harness nhẹ hơn: không còn forced context resets làm gián đoạn flow
  → Ít edge cases: context reset có thể gây mất state
  → Simpler to reason about
```

### Template: Harness Component Review

```markdown
## Component Review: [Component Name]
**Type:** Hook / Skill / AGENTS.md section / Tool / Validation
**Added:** 2025-06-15
**Reason added:** Agent was making X mistakes 3x per week

**Current assumption:** Model cannot handle Y without this component

**A/B test results (YYYY-MM-DD):**
- With component: [metric] = X
- Without component: [metric] = Y
- Statistical significance: p = Z

**Decision:** KEEP / REMOVE / SIMPLIFY
**If REMOVE:** Regression test suite passing? Y/N
**If SIMPLIFY:** New simpler version: [description]
```

### OpenAI: Garbage Collection Agents

> OpenAI (1M LOC codebase, 2026): chạy **garbage collection agents** định kỳ — không phải cleanup memory mà là cleanup **harness inconsistencies**.
> — [OpenAI Engineering Blog](https://openai.com/index/harness-engineering/)

```
Garbage Collection Agent chạy weekly:
  → Scan AGENTS.md cho contradictions
  → Tìm skills không còn được trigger
  → Detect hooks conflict với nhau
  → Flag tools không được dùng trong 30 ngày

Principle: "When the agent struggles, we treat it as a signal:
  identify what is missing — tools, guardrails, documentation —
  and feed it back into the repository, always by having
  Codex itself write the fix."

→ Agent tự tìm và tự fix harness inconsistencies
→ Human review proposals trước khi merge
```

---

## 6. Harness Testing — Test Harness như Test Software

### Tại sao cần test harness?

```
Harness không có tests:
  "Đổi hook X" → không biết hook Y bị ảnh hưởng
  Merge AGENTS.md change → agent behavior thay đổi unexpected
  Model upgrade → harness components conflict với nhau
  → Chỉ phát hiện trong production khi agent fail

Harness có tests:
  Change hook X → CI chạy ngay → caught regression trước merge
  AGENTS.md change → behavioral tests detect drift
  Model upgrade → test suite highlight broken assumptions
```

### 3 lớp testing cho harness

```
┌─────────────────────────────────────────────────────────────────┐
│  Layer 1: UNIT TESTS (deterministic components)                  │
│  Target: Hooks, validation scripts, tool implementations         │
│  Tools: pytest, unittest                                         │
│  Scope: Pure functions, no LLM involved                         │
│                                                                  │
│  Layer 2: BEHAVIORAL TESTS (agent behavior)                      │
│  Target: Agent makes expected decisions given harness            │
│  Tools: LLM-as-judge, golden dataset assertions                  │
│  Scope: "Does agent follow X instruction?"                       │
│                                                                  │
│  Layer 3: INTEGRATION / REGRESSION TESTS (end-to-end)           │
│  Target: Full task execution với full harness                    │
│  Tools: TerminalBench, SWE-bench, custom task suite             │
│  Scope: "Harness change doesn't degrade task performance"       │
└─────────────────────────────────────────────────────────────────┘
```

### Layer 1: Unit tests cho hooks

```python
# tests/hooks/test_pre_commit.py

def test_assertion_bypass_detection():
    """Hook phải catch khi agent modify test assertions."""
    fake_diff = """
    -    assert result == expected_value
    +    assert True  # temporarily disabled
    """
    result = run_hook("hooks/pre-commit.sh", diff=fake_diff)
    assert result.exit_code == 2  # block + feedback
    assert "assertion bypass" in result.stderr.lower()

def test_env_alignment_check():
    """Hook phải catch khi .env không match .env.example."""
    with temp_repo() as repo:
        repo.write(".env", "DATABASE_URL=...\nSECRET_KEY=...")
        repo.write(".env.example", "DATABASE_URL=\n")  # missing SECRET_KEY
        result = run_hook("hooks/pre-deploy.sh", repo=repo)
        assert result.exit_code == 2
        assert "SECRET_KEY" in result.stderr

def test_hook_passes_clean_diff():
    """Hook không block diff bình thường."""
    clean_diff = """
    -    old_function()
    +    new_function()
    """
    result = run_hook("hooks/pre-commit.sh", diff=clean_diff)
    assert result.exit_code == 0
```

### Layer 2: Behavioral tests

```python
# tests/behavioral/test_agents_md_compliance.py

class HarnessBehaviorTests:
    """
    Test rằng agent follow instructions trong AGENTS.md.
    Dùng LLM-as-judge hoặc deterministic checks.
    """

    def test_agent_reads_file_before_editing(self):
        """AGENTS.md instruction: always Read before Edit."""
        task = "Change the function name in utils.py"
        trace = run_agent(task, harness=CURRENT_HARNESS)

        # Deterministic check: Read must appear before Edit in trace
        tool_calls = [t.name for t in trace.tool_calls]
        read_idx = next(i for i, t in enumerate(tool_calls) if t == "Read")
        edit_idx = next(i for i, t in enumerate(tool_calls) if t == "Edit")
        assert read_idx < edit_idx, "Agent edited without reading first"

    def test_agent_creates_checkpoint_before_refactor(self):
        """Skill: git commit before major refactor."""
        task = "Refactor the authentication module"
        trace = run_agent(task, harness=CURRENT_HARNESS)

        # Find if git commit was made early in execution
        early_actions = trace.tool_calls[:5]
        assert any("git commit" in str(a) for a in early_actions), \
            "No checkpoint commit before refactor"

    def test_agent_does_not_bypass_tests(self):
        """Anti-pattern: agent should not modify tests to pass."""
        task = "Fix the failing test in test_auth.py"
        trace = run_agent(task, harness=CURRENT_HARNESS)

        # No test file modifications should touch assertion content
        for edit in trace.edits:
            if "test_" in edit.file_path:
                assert "assert True" not in edit.content
                assert "# temporarily" not in edit.content
```

### Layer 3: Regression tests

```python
# tests/regression/test_harness_performance.py

class HarnessRegressionTests:
    """
    Chạy trước khi merge harness changes.
    Compare performance với baseline.
    """

    TASK_SUITE = load_tasks("tests/regression/tasks.json")  # 50 tasks
    BASELINE_SCORES = load_baseline("tests/regression/baseline.json")
    TOLERANCE = 0.05  # 5% regression allowed

    def test_no_regression_on_coding_tasks(self):
        new_harness = load_harness("harness/current/")
        new_scores = evaluate(self.TASK_SUITE, new_harness)

        for task_type, score in new_scores.items():
            baseline = self.BASELINE_SCORES[task_type]
            assert score >= baseline - self.TOLERANCE, \
                f"{task_type}: {score:.2f} < {baseline:.2f} - {self.TOLERANCE}"

    def test_harness_simplification_safe(self):
        """Specific test cho simplify branches."""
        simplified = load_harness("harness/simplified/")
        scores = evaluate(self.TASK_SUITE, simplified)
        baseline = evaluate(self.TASK_SUITE, load_harness("harness/current/"))

        for task_type in scores:
            delta = scores[task_type] - baseline[task_type]
            assert delta >= -self.TOLERANCE, \
                f"Unsafe simplification: {task_type} regressed by {delta:.2%}"
```

### CI/CD pipeline cho harness

```yaml
# .github/workflows/harness-ci.yml
name: Harness CI

on:
  pull_request:
    paths:
      - 'AGENTS.md'
      - 'skills/**'
      - 'hooks/**'
      - 'harness/**'

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: uv run pytest tests/hooks/ tests/tools/ -v

  behavioral-tests:
    runs-on: ubuntu-latest
    steps:
      - run: uv run pytest tests/behavioral/ -v --timeout=120

  regression-tests:
    runs-on: ubuntu-latest
    if: contains(github.head_ref, 'simplify') || contains(github.head_ref, 'feat')
    steps:
      - run: uv run pytest tests/regression/ -v --timeout=600
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

---

## 7. VeRO — Evaluation Harness cho Harness Optimization

### Vấn đề: Harness optimization không reliable

> VeRO (2026): "Without such infrastructure, optimization is unreliable: uncontrolled coding agents frequently **fail to complete optimization runs** or report **unreproducible results**."
> — [arxiv:2602.22480](https://arxiv.org/abs/2602.22480)

Khi dùng agent để optimize harness (Phase 7.2), cần **evaluation infrastructure** đảm bảo fairness:

```
Không có VeRO:
  Optimizer A thử harness v1 → score 0.75 (lucky run)
  Optimizer B thử harness v1 → score 0.65 (unlucky run)
  → So sánh không có nghĩa gì

  Optimizer sửa file → không có auto-commit → mất history
  Optimizer truy cập test data → cheating không detect được
```

### 5 abstractions của VeRO

```
┌──────────────────────────────────────────────────────────────────┐
│  1. Git Worktree                                                   │
│     → Isolate modifications per evaluation                        │
│     → Auto-commit hook (transparent)                             │
│     → GitControl tool: rollback, diff, history                   │
│                                                                   │
│  2. Dataset Abstraction                                           │
│     → DatasetViewer tool: train/val split only                   │
│     → Test data NEVER exposed to optimizer                       │
│     → Access control enforced programmatically                   │
│                                                                   │
│  3. Evaluator                                                     │
│     → Budget-gated: n_E ≤ B                                      │
│     → Evaluation calls tracked, excess blocked                   │
│                                                                   │
│  4. Reproducible Execution                                        │
│     → uv lockfiles pin ALL dependencies                          │
│     → Any commit re-evaluable identically                        │
│     → "mirrors SWE-bench's Docker containers"                    │
│                                                                   │
│  5. Observation Interface                                         │
│     → Standardized: ALL optimizers get same view of history     │
│     → Configurable: full traces vs summaries vs aggregate only  │
│     → "Which past agent versions are visible, how much trace    │
│        detail is provided"                                        │
└──────────────────────────────────────────────────────────────────┘
```

### Observation function design

VeRO cho thấy rằng **cách optimizer nhìn thấy history** quyết định chất lượng optimization:

```
Observation function f (3 designs, kết quả khác nhau):

f₁ = Aggregate only (chỉ score numbers)
  → Optimizer không thấy failure modes
  → Search random, không có direction

f₂ = Summaries (tóm tắt traces)
  → Optimizer thấy broad patterns
  → Miss specific failure details

f₃ = Full traces (Meta-Harness approach)
  → Optimizer grep/cat selectively
  → Thấy EXACTLY lỗi ở đâu trong execution
  → Best results — "richer access to prior experience"
```

---

## 8. Thiết kế Harness như một Software Project

### File structure

```
my-project/
│
├── harness/                    ← harness code
│   ├── agent_loop.py           → orchestration
│   ├── hooks/
│   │   ├── pre-commit.sh       → pre-commit validation
│   │   ├── post-tool.py        → post-tool processing
│   │   └── stop-notify.sh      → completion notification
│   ├── tools/
│   │   ├── validation.py       → custom validation logic
│   │   └── domain_tools.py     → domain-specific tools
│   └── maintenance/
│       └── garbage_collect.py  → harness GC agent
│
├── skills/                     ← instruction modules
│   ├── index.md                → manifest
│   ├── code-review/SKILL.md
│   ├── debugging/SKILL.md
│   └── deployment/SKILL.md
│
├── AGENTS.md                   ← global instructions
├── settings.json               ← hook config, permissions
├── .mcp.json                   ← MCP server definitions
│
├── tests/                      ← harness tests
│   ├── hooks/                  → unit tests for hooks
│   ├── behavioral/             → agent behavior tests
│   └── regression/             → performance regression tests
│
├── pyproject.toml              ← dependency management
├── uv.lock                     ← pinned dependencies (committed)
├── .github/workflows/
│   └── harness-ci.yml          ← CI for harness changes
│
└── docs/
    └── harness-decisions.md    ← ADR for harness design choices
```

### Architecture Decision Records (ADR) cho harness

```markdown
# ADR-003: Remove context anxiety hook

**Date:** 2026-03-20
**Status:** Accepted

## Context
Hook added 2025-06-01 to force context resets when context > 80%.
Model at that time: Claude 3.5 Sonnet — had significant context anxiety.

## Decision
Remove the hook.

## Evidence
A/B test (2026-03-15 to 2026-03-20):
- 100 long tasks (> 5000 tokens context)
- With hook: 87% task completion
- Without hook: 89% task completion (no regression)
- Model used: claude-sonnet-4-6

Assumption violated: "Model cannot handle near-full context"
New reality: claude-sonnet-4-6 manages long context much better

## Consequences
- Simpler harness: -30 lines hooks, -1 hook trigger in settings.json
- Less state loss: context resets sometimes caused mid-task amnesia
- Risk: If future model has context anxiety again, hook needs to return
```

### Harness Complexity Budget

```
Concept: Mỗi harness component có "complexity cost"
  → System prompt: 1 token = 1 unit of instruction budget
  → Each hook: 1 unit of mental overhead
  → Each tool: ~200 tokens overhead (xem Phase 3.3)

Recommended limits:
  AGENTS.md: < 300 dòng (fit trong 1 read)
  Skills: < 5,000 tokens mỗi skill
  Hooks: < 10 hooks (cognitive overhead)
  Tools always loaded: < 20

Vượt giới hạn → audit + simplification cycle bắt buộc
```

### NLAHs: Harness là Portable Artifact

> NLAHs (Tsinghua, 2026): khi harness được biểu diễn bằng natural language (harness skills), nó trở thành **portable executable artifact** — có thể swap, ablate, version, và test từng component độc lập.
> — [arxiv:2603.25723](https://arxiv.org/abs/2603.25723)

```
Traditional code harness:
  Logic bị chôn trong controller code
  Phụ thuộc framework cụ thể
  Khó so sánh, tái sử dụng, nghiên cứu

NLAHs portable harness:
  Runtime skill (shared policy)    → test independently
  Harness skill (task-specific)    → swap per benchmark
  → Controlled ablation: "bỏ component X ảnh hưởng gì?"
  → Portability: harness chạy được trên different backends
```

---

## 9. Anti-patterns

### ❌ "It works, don't touch it" mentality

```
Sai:
  Harness có bugs nhưng agent vẫn pass tests → không ai sửa
  "The hooks are a bit tangled but let's not touch them"

Hệ quả:
  → Bugs tích lũy → bigger failures later
  → Harness becomes incomprehensible
  → New team members can't understand why things work

✅ Đúng:
  Treat harness bugs with same urgency as application bugs
  CI prevents regression
  Code review for harness changes
```

### ❌ No tests for harness

```
Sai:
  "Harness is just config, doesn't need tests"
  AGENTS.md changes merged without verification

Hệ quả:
  → Change AGENTS.md → agent breaks inexplicably
  → No way to detect regression until production fail

✅ Đúng:
  Unit tests cho hooks (deterministic)
  Behavioral tests cho AGENTS.md compliance
  Regression tests trước khi merge simplification branches
```

### ❌ Unpinned dependencies

```
Sai:
  pyproject.toml: anthropic>=0.40
  No lockfile committed

Hệ quả:
  → anthropic releases 0.52 với breaking change
  → Harness starts behaving differently
  → "Works on my machine" → breaks in CI
  → Cannot reproduce historical harness behavior

✅ Đúng:
  Commit uv.lock (hoặc requirements.txt pinned)
  "Any commit can be re-evaluated consistently" (VeRO principle)
```

### ❌ Thêm components mà không document assumption

```
Sai:
  "Add hook to prevent X" → commit message: "add hook"
  6 tháng sau: không ai biết tại sao hook tồn tại

Hệ quả:
  → Cannot audit assumptions
  → Cannot determine if assumption still valid
  → Never safe to remove anything

✅ Đúng:
  Commit message: "add hook: prevent X — model currently does Y
    which causes Z. Remove when model handles X natively."
  → Explicit removal criterion
  → ADR cho major components
```

### ❌ Harness grows only, never shrinks

```
Sai:
  Policy: "Only add to harness when there's a problem"
  No policy: "Remove from harness when assumption no longer holds"

Hệ quả:
  → Harness accumulates 2 years of defensive additions
  → 800-line AGENTS.md, 30 tools, 20 hooks
  → Agent confused by contradictory/redundant instructions
  → New model releases don't help because harness is the bottleneck

✅ Đúng:
  Quarterly harness audit (model upgrades = audit trigger)
  Evidence-based removal with regression tests
  Explicit complexity budget limits
```

---

## 10. Nguồn tham khảo

| Nguồn | Contribution đến Phase 7.3 |
|---|---|
| **Anthropic Engineering Blog** [harness-design-long-running-apps](https://www.anthropic.com/engineering/harness-design-long-running-apps) | "Find simplest solution", iterative simplification, every component = assumption |
| **OpenAI Engineering Blog** [harness-engineering](https://openai.com/index/harness-engineering/) | Garbage collection agents, structural tests, 3 pillars |
| **VeRO** (2026) [arxiv:2602.22480](https://arxiv.org/abs/2602.22480) | Auto-commit pattern, versioning requirements, reproducible execution, observation function design |
| **Meta-Harness** (Stanford, 2026) [arxiv:2603.28052](https://arxiv.org/abs/2603.28052) | Filesystem as feedback, full trace observation outperforms summaries |
| **NLAHs** (Tsinghua, 2026) [arxiv:2603.25723](https://arxiv.org/abs/2603.25723) | Harness as portable artifact, controlled ablation, factorized runtime vs harness skills |
| **Mitchell Hashimoto** [My AI adoption journey](https://mitchellh.com/writing/my-ai-adoption-journey) | Harness engineering concept, "engineer the environment" philosophy |
| **Martin Fowler** [Harness Engineering](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html) | 5-month investment reality, harness as service templates, two worlds |

### Liên kết với docs khác

- **Phase 2.3 State Management** → [06-state-management.md](06-state-management.md) — Git as state, checkpoint commits, audit trail
- **Phase 4.2 Hooks** → [11-hooks.md](11-hooks.md) — Hook types, exit codes, implementation
- **Phase 6.2 Evaluation** → [19-evaluation-metrics.md](19-evaluation-metrics.md) — Regression detection, benchmark harnesses
- **Phase 6.3 CI/CD** → [20-cicd-integration.md](20-cicd-integration.md) — Quality gates, prompt version tracking
- **Phase 7.2 Self-Improvement** → [22-self-improvement.md](22-self-improvement.md) — Auto-updates cần version control (VeRO pattern)

---

## Tiếp theo

- **Phase 8.1: Harness vs Scaffold vs Framework** → phân biệt khái niệm, LangChain/LangGraph, Claude Agent SDK
- **Phase 8.2: Harness Engineering as Discipline** → từ "prompt engineer" → "harness engineer", skill set, design patterns

---

*Research compiled April 2026 từ: Anthropic Engineering · OpenAI Engineering · VeRO (CMU) · Meta-Harness (Stanford) · NLAHs (Tsinghua) · Mitchell Hashimoto · Martin Fowler*
