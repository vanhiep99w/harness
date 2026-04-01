# Generator-Evaluator Pattern — Agent đánh giá Agent

> **Phase 5.4** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Safety & Validation** — "Model không được làm gì"
>
> Nguồn: [Anthropic — Harness Design for Long-running Apps](https://www.anthropic.com/engineering/harness-design-long-running-apps), VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480), Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329), [Anthropic — Effective Harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477)

---

## Mục lục

1. [Generator-Evaluator Pattern là gì?](#1-generator-evaluator-pattern-là-gì)
2. [Tại sao Generator-Evaluator là Phase 5.4?](#2-tại-sao-generator-evaluator-là-phase-54)
3. [GAN-inspired Loop — Generator tạo, Evaluator phê bình](#3-gan-inspired-loop--generator-tạo-evaluator-phê-bình)
4. [Evaluator dùng Playwright — Click-test thực tế](#4-evaluator-dùng-playwright--click-test-thực-tế)
5. [Grading Criteria — Biến subjective → gradable](#5-grading-criteria--biến-subjective--gradable)
6. [Threshold-based Pass/Fail — Criterion fail → Redo](#6-threshold-based-passfail--criterion-fail--redo)
7. [Tuning Evaluator Skepticism](#7-tuning-evaluator-skepticism)
8. [Sprint Contracts — Đồng thuận trước khi build](#8-sprint-contracts--đồng-thuận-trước-khi-build)
9. [Three-Agent Architecture — Planner + Generator + Evaluator](#9-three-agent-architecture--planner--generator--evaluator)
10. [VeRO — Agent tối ưu Agent có hệ thống](#10-vero--agent-tối-ưu-agent-có-hệ-thống)
11. [Khi nào CẦN và khi nào KHÔNG cần Evaluator](#11-khi-nào-cần-và-khi-nào-không-cần-evaluator)
12. [Anti-patterns](#12-anti-patterns)
13. [Nguồn tham khảo](#13-nguồn-tham-khảo)

---

## 1. Generator-Evaluator Pattern là gì?

### Định nghĩa

> **Generator-Evaluator Pattern** = kiến trúc multi-agent trong đó một agent **tạo ra output** (generator) và một agent **riêng biệt đánh giá chất lượng** output đó (evaluator), tạo thành vòng lặp feedback liên tục — lấy cảm hứng từ Generative Adversarial Networks (GANs).

### Core insight

> "When asked to evaluate work they've produced, agents tend to respond by confidently praising the work—even when, to a human observer, the quality is obviously mediocre."
> — Anthropic, Harness Design

```
VẤN ĐỀ CỐT LÕI: Self-evaluation bias

Agent TỰ ĐÁNH GIÁ công việc của mình:
  → "This implementation looks great! ✅"
  → "All features working as expected! ✅"
  → Thực tế: bugs, missing features, mediocre quality
  → Agent = pathological optimist khi đánh giá chính mình

GIẢI PHÁP: Tách generator khỏi evaluator

  Generator: tạo code, design, features
  Evaluator: phê bình, tìm lỗi, cho điểm
  → Adversarial feedback loop
  → "By engineering conflict, you engineer progress"
```

### Phép ẩn dụ

```
Self-evaluation = tự chấm bài kiểm tra của mình
  → Thiên vị, bỏ qua lỗi
  → "Tôi chắc đúng rồi" → thực tế sai 30%

Generator-Evaluator = giáo viên chấm bài cho học sinh
  → Khách quan, tìm lỗi chủ động
  → Feedback cụ thể: "Câu 3 sai vì..."
  → Học sinh (generator) sửa dựa trên feedback
  → Loop cho đến khi đạt yêu cầu

Sprint Contract = đề bài rõ ràng
  → Trước khi làm bài: thống nhất "done" trông như thế nào
  → Evaluator chấm dựa trên tiêu chí đã thống nhất
  → Không có "moving goalpost"
```

---

## 2. Tại sao Generator-Evaluator là Phase 5.4?

### Mối liên hệ

```
Phase 5.1: Permissions   → CAN agent do this?
Phase 5.2: Verification  → IS output valid?
Phase 5.3: Structure      → DOES it follow rules?
Phase 5.4: Gen-Eval       → IS the QUALITY good enough? ← BẠN ĐANG Ở ĐÂY
```

Generator-Evaluator là đỉnh cao của Safety & Validation vì:
- **Permissions (5.1)**: generator và evaluator đều chạy trong sandbox
- **Verification (5.2)**: evaluator thực hiện action verification chuyên sâu
- **Structure (5.3)**: evaluator kiểm tra structural compliance
- **Gen-Eval (5.4)**: kết hợp TẤT CẢ + subjective quality assessment

Đặc biệt quan trọng cho:
- **Subjective tasks**: frontend design, UX, copy — không có binary test
- **Complex tasks**: full-stack apps — cần QA toàn diện
- **Long-running tasks**: multi-hour builds — quality drift over time
- **Phase 7**: multi-sprint execution cần per-sprint QA

---

## 3. GAN-inspired Loop — Generator tạo, Evaluator phê bình

### Cơ chế

```
GAN (Generative Adversarial Network):
  Generator: tạo fake images
  Discriminator: phân biệt real vs fake
  → Adversarial training → cả hai improve

Generator-Evaluator Pattern (cho coding agents):
  Generator: tạo code/design/features
  Evaluator: đánh giá chất lượng, tìm bugs
  → Adversarial feedback → generator improves

┌───────────┐     ┌──────────────┐
│ Generator │────►│  Evaluator   │
│           │     │              │
│ Creates   │     │ Scores each  │
│ code/     │     │ criterion    │
│ design    │     │              │
│           │◄────│ Detailed     │
│ Iterates  │     │ critique +   │
│ based on  │     │ pass/fail    │
│ feedback  │     │              │
└───────────┘     └──────────────┘
      ↕                  ↕
  5-15 iterations    Uses Playwright MCP
  per generation     to test live app
```

### Tại sao tách riêng?

```
Self-evaluation (1 agent):
  ❌ Agent viết code → tự review → "looks good to me"
  ❌ Bias: inclined to praise own work
  ❌ Tests superficially, misses edge cases
  ❌ Talks itself out of real issues

Separate evaluator (2 agents):
  ✅ Generator viết code → evaluator review
  ✅ Evaluator CAN be tuned to be skeptical
  ✅ Tests thoroughly, probes edge cases
  ✅ Gives concrete, actionable feedback

Key insight:
  "Tuning a standalone evaluator to be skeptical turns out
   to be far more tractable than making a generator critical
   of its own work."
  — Anthropic
```

---

## 4. Evaluator dùng Playwright — Click-test thực tế

### Evaluator KHÔNG chỉ đọc code

```
Evaluator PHẢI tương tác với live application:

❌ Evaluator đọc source code → "code looks correct"
   → Misses runtime bugs
   → Misses UI issues
   → Misses integration problems

✅ Evaluator dùng Playwright MCP:
   → Navigate the live page
   → Click buttons, fill forms
   → Screenshot each step
   → Inspect DOM state
   → Test API endpoints
   → Verify database state
   → "Test as a human user would"
```

### Playwright MCP trong evaluator

```
Evaluator workflow:

1. Generator completes sprint
2. Evaluator receives sprint contract (criteria)
3. Evaluator LAUNCHES Playwright MCP
4. Evaluator navigates running app:
   → Opens browser to localhost
   → Clicks through UI features
   → Takes screenshots
   → Studies implementation carefully
5. Evaluator scores each criterion
6. Evaluator writes detailed critique:
   → "Rectangle fill tool only places tiles at
      drag start/end points instead of filling region.
      fillRectangle function exists but isn't triggered
      properly on mouseUp."
7. Feedback flows back to generator
8. Generator fixes issues, next iteration
```

### Real evaluator findings (Anthropic)

| Sprint Contract Criterion | Evaluator Finding |
|---|---|
| Rectangle fill tool allows click-drag to fill area | **FAIL** — Tool only places tiles at drag start/end points instead of filling region |
| User can select and delete entity spawn points | **FAIL** — Delete key handler requires both `selection` and `selectedEntityId`, but clicking only sets one |
| User can reorder animation frames via API | **FAIL** — PUT route defined after `/{frame_id}` routes, FastAPI matches "reorder" as integer → 422 error |

---

## 5. Grading Criteria — Biến subjective → gradable

### 4 criteria cho frontend design

> "'Is this design beautiful?' is hard to answer consistently, but 'does this follow our principles for good design?' gives Claude something concrete to grade against."
> — Anthropic

| Criterion | Mô tả | Weight |
|---|---|---|
| **Design Quality** | Coherent whole? Colors, typography, layout combine to create distinct mood? | **High** |
| **Originality** | Custom decisions or template defaults? Penalize "AI slop" patterns (purple gradients, white cards) | **High** |
| **Craft** | Technical execution: typography hierarchy, spacing, color harmony, contrast ratios | Normal |
| **Functionality** | Usability independent of aesthetics | Normal |

### Tại sao weight Design & Originality cao hơn?

```
Claude defaults:
  → Craft: naturally good (technical competence comes free)
  → Functionality: naturally good (usability handled by default)
  → Design Quality: bland, safe, predictable
  → Originality: template-like, "AI slop" patterns

By weighting Design & Originality higher:
  → Push model toward aesthetic risk-taking
  → Penalize generic defaults explicitly
  → Force creative leaps (ví dụ: 2D page → 3D spatial experience)
  → "The wording of criteria shaped output character
     in ways I didn't fully anticipate"
```

### Adapted criteria cho full-stack

```
Full-stack QA criteria (adapted from frontend):

1. PRODUCT DEPTH: Does the feature work end-to-end?
   → Not just UI, but API + database + integration

2. FUNCTIONALITY: All contract criteria met?
   → Each criterion tested individually
   → Edge cases probed

3. VISUAL DESIGN: Does it look good and feel polished?
   → Layout, responsiveness, visual consistency

4. CODE QUALITY: Clean, maintainable, follows conventions?
   → Architecture compliance, no tech debt
```

---

## 6. Threshold-based Pass/Fail — Criterion fail → Redo

### Hard thresholds

```
Scoring system:

  Evaluator scores each criterion (1-10 hoặc pass/fail)
  Each criterion has a HARD THRESHOLD
  If ANY ONE criterion falls below threshold → SPRINT FAILS
  Generator receives detailed feedback → fix and resubmit

Example:
  Sprint 3 — Level Editor:
  ┌─────────────────────────────┬───────┬────────────┐
  │ Criterion                   │ Score │ Threshold  │
  ├─────────────────────────────┼───────┼────────────┤
  │ Tile placement              │ 9/10  │ 7/10 ✅    │
  │ Rectangle fill tool         │ 3/10  │ 7/10 ❌    │
  │ Entity spawn points         │ 4/10  │ 7/10 ❌    │
  │ Layer management            │ 8/10  │ 7/10 ✅    │
  │ Grid snap                   │ 9/10  │ 7/10 ✅    │
  └─────────────────────────────┴───────┴────────────┘
  → Sprint FAILS: 2 criteria below threshold
  → Generator receives specific feedback for each ❌
  → Generator fixes those specific issues
  → Evaluator re-evaluates
```

### Tại sao hard thresholds?

```
Without thresholds:
  → Evaluator: "Some issues, but overall OK. 7/10"
  → Generator proceeds with bugs
  → Bugs accumulate across sprints
  → Final product: "looks impressive but has real bugs"

With thresholds:
  → Evaluator: "Criterion X failed. Must fix before proceeding."
  → Generator CANNOT skip failed criteria
  → Each sprint exits clean
  → Final product: genuinely functional
```

---

## 7. Tuning Evaluator Skepticism

### Vấn đề: Evaluator cũng là LLM

```
Raw evaluator (no tuning):
  → Identifies legitimate issues
  → Then talks itself into "not a big deal"
  → Approves mediocre work
  → Tests superficially, misses edge cases
  → "Claude is a poor QA agent out of the box"

Tuned evaluator:
  → Skeptical by default
  → Probes edge cases actively
  → Catches bugs that code review misses
  → Grades aligned with human preferences
```

### Tuning process

```
Evaluator tuning loop:

1. Run evaluator on generated output
2. Read evaluator's logs carefully
3. Find examples where evaluator's judgment ≠ your judgment
4. Update evaluator's prompt to address gaps:
   → "Be more skeptical about [specific pattern]"
   → "Always test [specific edge case]"
   → "Don't accept [specific shortcut]"
5. Repeat until evaluator grades reasonably
6. Calibrate with few-shot examples + detailed score breakdowns

"It took several rounds of this development loop before
 the evaluator was grading in a way that I found reasonable."
 — Anthropic
```

### Few-shot calibration

```
Calibrate evaluator with examples:

EXAMPLE 1 (Low score):
  Input: Generic white-cards-on-purple-gradient landing page
  Score: Design 3/10, Originality 2/10
  Reason: "Template defaults, no custom decisions,
           telltale AI-generated patterns"

EXAMPLE 2 (High score):
  Input: 3D spatial gallery with CSS perspective navigation
  Score: Design 9/10, Originality 9/10
  Reason: "Deliberate creative choices, distinct identity,
           unexpected spatial interaction model"

→ Few-shot examples align evaluator with your preferences
→ Reduce score drift across iterations
→ Evaluator learns WHAT you consider good vs mediocre
```

---

## 8. Sprint Contracts — Đồng thuận trước khi build

### Contract negotiation

```
BEFORE each sprint:

1. Generator proposes what it will build:
   → Features, implementation approach
   → How success will be verified

2. Evaluator reviews proposal:
   → Is generator building the right thing?
   → Are verification criteria specific enough?
   → Does it align with product spec?

3. Generator and evaluator NEGOTIATE:
   → Iterate until both agree
   → Contract = shared understanding of "done"

4. Generator builds against contract

5. Evaluator grades against contract criteria

Communication via FILES:
  → One agent writes a file
  → Other agent reads and responds
  → In same file or new file
  → Asynchronous, structured, traceable
```

### Tại sao contracts matter?

```
Without contract:
  → Generator builds what it thinks is right
  → Evaluator judges by different standards
  → Disagreement → wasted iterations
  → Moving goalposts

With contract:
  → Shared definition of "done"
  → Evaluator knows EXACTLY what to test
  → Generator knows EXACTLY what to deliver
  → No ambiguity
  → Sprint 3 contract had 27 criteria for level editor alone!
```

---

## 9. Three-Agent Architecture — Planner + Generator + Evaluator

### Architecture

```
┌──────────────┐
│   Planner    │
│              │
│ Expands 1-   │
│ sentence     │
│ prompt →     │
│ full product │
│ spec         │
│ (16 features,│
│  10 sprints) │
└──────┬───────┘
       │ Spec
       ↓
┌──────────────┐      ┌──────────────┐
│  Generator   │◄────►│  Evaluator   │
│              │      │              │
│ Works in     │      │ QA agent:    │
│ sprints,     │ file │ Playwright   │
│ 1 feature    │ comm │ MCP to test  │
│ at a time    │      │ live app     │
│              │      │              │
│ React/Vite/  │      │ Grades each  │
│ FastAPI/     │      │ criterion    │
│ SQLite stack │      │              │
│              │      │ Hard threshold│
│ Git for      │      │ per criterion│
│ version ctrl │      │              │
└──────────────┘      └──────────────┘
```

### Results comparison

```
Single agent (Opus 4.5):
  → Time: ~20 minutes
  → Cost: ~$9
  → Result: Barely-functional prototype
  → Bugs, missing features, superficial

Three-agent harness (Opus 4.5):
  → Time: ~6 hours
  → Cost: ~$200
  → Result: Rich, polished, genuinely useful application
  → 16 features across 10 sprints
  → Evaluator caught real bugs throughout

"This isn't a 2x improvement; it's a phase change in capability."

Simplified harness (Opus 4.6):
  → Planner + Generator (single pass) + Evaluator (end-of-run)
  → Cheaper, faster with better model
  → Evaluator still catches "last mile" issues:
    "Audio recording is still stub-only"
    "Clip resize by edge drag not implemented"
    "Effect visualizations are numeric sliders, not graphical"
```

---

## 10. VeRO — Agent tối ưu Agent có hệ thống

### Formal optimization framework

> VeRO (Scale AI, 2026): "No existing benchmark frames agent optimization as a code generation task and measures coding agents on their ability to improve other agents."
> — [arxiv:2602.22480](https://arxiv.org/abs/2602.22480)

```
VeRO generalizes Generator-Evaluator into formal framework:

  OPTIMIZER (coding agent) = evaluator + modifier
  TARGET AGENT = generator being optimized
  EVALUATION FUNCTION = scoring mechanism

Key abstractions:
  1. Git Worktree: version every modification as commit
  2. Dataset: train/val/test splits with access control
  3. Filesystem: pattern-based permission control
  4. Experiment Database: all traces, scores, histories
  5. Evaluator: budget-controlled, reproducible execution

Typical optimization loop:
  1. Inspect: read dataset, traces, code
  2. Hypothesize & Implement: LLM proposes edit
  3. Evaluate: run target agent, compute metrics
  4. Iterate: if worse → rollback; if better → keep
  5. Return best version
```

### Key findings

```
VeRO benchmark results (GPT-4.1 mini as target):

  Best configuration: VERO Default + Sonnet
  → Average improvement: 0.50 → 0.61 (+22%)
  → Best on GAIA: 0.07 → 0.26 (3.7x improvement)
  → Best on SimpleQA: 0.61 → 0.73 (+20%)

  Claude Code Pure (no VERO tools):
  → Average: 0.50 → 0.53 (+6%)
  → Without structured evaluation → limited improvement

Key insight:
  → Structured evaluation infrastructure matters MORE
     than raw optimizer capability
  → Same model with VERO tools >> same model without
  → Optimizers default to prompt modifications
  → Limited diversity in changes → limited improvement
```

---

## 11. Khi nào CẦN và khi nào KHÔNG cần Evaluator

### Decision framework

> "The evaluator is not a fixed yes-or-no decision. It is worth the cost when the task sits beyond what the current model does reliably solo."
> — Anthropic

```
KHÔNG cần evaluator:
  ├── Task đơn giản (1 file edit, refactoring)
  ├── Model đã rất capable cho task đó
  ├── Binary verification available (tests pass/fail)
  └── Cost/time constraint tight

CẦN evaluator:
  ├── Subjective quality (design, UX, copy)
  │   → Không có binary test cho "is this beautiful?"
  ├── Complex multi-sprint builds
  │   → Quality drift over time
  │   → Generator cuts corners in later sprints
  ├── Task ở edge of model capability
  │   → Model sometimes succeeds, sometimes fails
  │   → Evaluator catches failures model can't self-detect
  └── High-stakes delivery
      → Cost of shipping bugs > cost of evaluator

As models improve:
  → Evaluator boundary moves outward
  → Tasks that NEEDED evaluator → now handled solo
  → But edge-of-capability tasks ALWAYS benefit
  → "Every component in a harness encodes an assumption
     about what the model can't do on its own,
     and those assumptions are worth stress testing"
```

### Cost-benefit analysis

```
Evaluator costs:
  → Extra tokens (evaluator reasoning + Playwright interactions)
  → Extra time (each evaluation cycle = real wall-clock time)
  → Tuning effort (several rounds to calibrate)
  → Complexity (multi-agent orchestration)

Evaluator benefits:
  → Catches bugs invisible from code alone
  → Prevents quality degradation over long runs
  → Forces generator to actually implement features (not stub)
  → Enables subjective quality improvement (design, UX)
  → Phase change in output quality

Rule of thumb:
  → If task takes < 30 minutes → probably don't need evaluator
  → If task takes > 2 hours → evaluator almost certainly adds value
  → If task is subjective → evaluator essential
```

---

## 12. Anti-patterns

### 12.1 Self-evaluation instead of separate evaluator

```
❌ Agent evaluates its own work:
   → "This implementation looks great! Ship it!"
   → Self-evaluation bias → mediocre output accepted
   → Agent praises own work even when obviously flawed

✅ Separate evaluator agent:
   → Generator creates, evaluator critiques
   → Evaluator can be tuned to be skeptical
   → Adversarial dynamic drives improvement
```

### 12.2 Evaluator reads code instead of testing app

```
❌ Evaluator reviews source code:
   → "Code structure looks clean ✅"
   → Misses runtime bugs, UI issues, integration problems

✅ Evaluator uses Playwright MCP:
   → Navigates live application
   → Clicks buttons, fills forms, screenshots
   → Catches bugs invisible from code review
   → "Test as a human user would"
```

### 12.3 Vague criteria

```
❌ "Is this design good?"
   → Inconsistent answers
   → Evaluator defaults to generous grading

✅ Specific, weighted criteria:
   → Design Quality (high weight): coherent whole?
   → Originality (high weight): custom decisions?
   → Craft (normal): technical execution?
   → Functionality (normal): usability?
   → With few-shot calibration examples
```

### 12.4 No threshold enforcement

```
❌ Average score determines pass/fail:
   → One criterion scores 10/10
   → Another scores 2/10
   → Average: 6/10 → "pass"
   → Critical issue ignored

✅ Per-criterion hard thresholds:
   → EACH criterion must meet minimum
   → ANY criterion below threshold → FAIL
   → Generator must fix specific failures
```

### 12.5 No sprint contract

```
❌ Generator builds, evaluator judges by own standards:
   → Disagreement on what "done" means
   → Wasted iterations
   → Moving goalposts

✅ Sprint contract negotiated BEFORE building:
   → Shared definition of "done"
   → Specific testable criteria
   → Both agree before code is written
```

### 12.6 Evaluator not tuned

```
❌ Default evaluator (no tuning):
   → "Claude is a poor QA agent out of the box"
   → Identifies issues then talks itself out of them
   → Tests superficially, misses edge cases

✅ Tuned evaluator:
   → Read logs, find judgment divergence
   → Update prompt to address gaps
   → Few-shot calibration
   → "Several rounds before grading reasonably"
```

---

## 13. Nguồn tham khảo

### Research Papers

| Paper | Key Finding |
|---|---|
| VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480) | Formal agent optimization framework; versioned snapshots, budget-controlled eval, structured traces |
| Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052) | Outer-loop harness optimization; filesystem-based history access; +7.7 points improvement |
| AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329) | Learned verification via tree search; code-based evaluation > text-based |
| Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477) | Model-harness co-training; RL-based agent trained within harness constraints |

### Thực hành

| Source | Nội dung |
|---|---|
| [Anthropic — Harness Design](https://www.anthropic.com/engineering/harness-design-long-running-apps) | GAN-inspired Generator-Evaluator; 4 grading criteria; Playwright MCP; sprint contracts; tuning evaluator skepticism |
| [Anthropic — Effective Harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | Feature list as verification spec; incremental progress; context resets |
| [OpenAI — Harness Engineering](https://openai.com/index/harness-engineering/) | Agent-to-agent review loops before merging; background cleanup agents |
| [LangChain — Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) | Same model, only harness change: outside Top 30 → Top 5 |

---

## Tiếp theo

- **Phase 6: Observability** → logging, tracing (OTel), quality metrics, execution traces
- **Phase 7: Long-running** → multi-sprint execution, context resets, structural drift prevention
- **Phase 8: Meta-optimization** → harness tối ưu harness, recursive self-improvement

---

*Research compiled April 2026 từ: Anthropic (Harness Design, Effective Harnesses) · VeRO (Scale AI) · Meta-Harness (Stanford) · AutoHarness (Google DeepMind) · Composer 2 (Cursor) · OpenAI · LangChain*
