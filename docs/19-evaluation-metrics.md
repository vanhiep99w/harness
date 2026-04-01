# Evaluation & Metrics — Đánh giá agent có sẵn sàng ra trận chưa

> **Phase 6.2** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Observability & CI/CD** — "Biết chuyện gì đang xảy ra"
>
> Nguồn: LLM Readiness Harness [arxiv:2603.27355](https://arxiv.org/abs/2603.27355), VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480), Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), [Anthropic — Demystifying Evals](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents), [LangChain — Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/), [Terminal-Bench](https://www.tbench.ai/)

---

## Mục lục

1. [Evaluation & Metrics là gì?](#1-evaluation--metrics-là-gì)
2. [Tại sao Evaluation & Metrics là Phase 6.2?](#2-tại-sao-evaluation--metrics-là-phase-62)
3. [Readiness Scores — Multi-dimensional Scoring](#3-readiness-scores--multi-dimensional-scoring)
4. [Scenario-based Weighting — cost-first, risk-first, SLA-first](#4-scenario-based-weighting--cost-first-risk-first-sla-first)
5. [Pareto Frontiers — Cost vs Quality Tradeoff](#5-pareto-frontiers--cost-vs-quality-tradeoff)
6. [Regression Detection — So sánh Versions](#6-regression-detection--so-sánh-versions)
7. [Benchmark Harnesses — TerminalBench, SWE-bench](#7-benchmark-harnesses--terminalbench-swe-bench)
8. [Thiết kế Evaluation cho Harness](#8-thiết-kế-evaluation-cho-harness)
9. [Anti-patterns](#9-anti-patterns)
10. [Nguồn tham khảo](#10-nguồn-tham-khảo)

---

## 1. Evaluation & Metrics là gì?

### Định nghĩa

> **Evaluation & Metrics** = hệ thống đo lường, chấm điểm, và so sánh hiệu suất của agent/pipeline trên nhiều dimension đồng thời — bao gồm chất lượng, chi phí, tốc độ, an toàn, và độ tin cậy — nhằm đưa ra **quyết định triển khai có cơ sở dữ liệu** thay vì dựa vào cảm tính.

### Core insight

> "Readiness is not a single metric."
> — LLM Readiness Harness [arxiv:2603.27355](https://arxiv.org/abs/2603.27355)

Trong traditional software, evaluation thường đơn giản: test pass hay fail, latency trong SLA hay không. Nhưng với LLM agents, evaluation PHỨC TẠP HƠN BỘI PHẦN vì:

1. **Multi-dimensional quality** — agent có thể đúng về nội dung nhưng vi phạm policy, hoặc chất lượng cao nhưng quá chậm → cần đánh giá trên nhiều chiều đồng thời
2. **Cost-quality tradeoff** — model lớn hơn không nhất thiết tốt hơn khi tính đến cost và latency → cần Pareto frontiers để so sánh
3. **Silent regressions** — prompt thay đổi, model update, context drift → không có đánh giá tự động thì không phát hiện được
4. **Harness matters more than model** — cùng model, thay harness → hiệu suất thay đổi đến 6× → cần benchmark chính xác

```
VẤN ĐỀ CỐT LÕI: "Model nào tốt nhất?" là câu hỏi SAI

Câu hỏi đúng:
  → "Pipeline nào tốt nhất cho SCENARIO cụ thể này?"
  → "Model A tốt hơn B ở dimension nào, và trade-off ra sao?"
  → "Prompt v2 có gây regression không so với v1?"
  → "Harness config mới có nằm trên Pareto frontier không?"

KHÔNG có evaluation:
  → Chọn model đắt nhất vì "chắc nó tốt nhất"
  → Deploy prompt mới mà không biết nó phá policy
  → Không biết system đã degrade 20% trong tháng qua

CÓ evaluation:
  → Readiness score cho thấy: gpt-4.1-mini tốt hơn gpt-5.2 trên FiQA
  → Regression gate bắt: prompt v2 gây policy violation trên 97% test cases
  → Pareto frontier chỉ ra: best bang-for-buck là model nhỏ + good harness
```

### Vị trí trong Harness Architecture

```
┌──────────────────────────────────────────────────┐
│                    HARNESS                        │
│                                                  │
│  1. Context Engineering  ──────┐                 │
│  2. Control Flow        ──────┤                 │
│  3. Tools & Permissions ──────┤  ← Tất cả đều  │
│  4. Validation & Safety ──────┤    emit traces  │
│                               │                 │
│  ┌────────────────────────────▼──────────────┐   │
│  │ 5. OBSERVABILITY & CI/CD                  │   │
│  │    6.1 Logging & Tracing                  │   │
│  │    ┌──────────────────────────────────┐    │   │
│  │    │ 6.2 EVALUATION & METRICS ◀━━ HERE│   │   │
│  │    │     • Readiness scores           │    │   │
│  │    │     • Scenario-based weighting   │    │   │
│  │    │     • Pareto frontiers           │    │   │
│  │    │     • Regression detection       │    │   │
│  │    │     • Benchmark harnesses        │    │   │
│  │    └──────────────────────────────────┘    │   │
│  │    6.3 CI/CD Integration                  │   │
│  └───────────────────────────────────────────┘   │
│                                                  │
│          ┌──────────────────────┐                │
│          │   🧠 LLM (weights)  │                │
│          └──────────────────────┘                │
└──────────────────────────────────────────────────┘
```

---

## 2. Tại sao Evaluation & Metrics là Phase 6.2?

### Prerequisite chain

```
Phase 1-2: Context Engineering   → biết agent nhìn thấy gì
Phase 3:   Control Flow          → biết agent chạy như thế nào
Phase 4:   Tools & Permissions   → biết agent làm được gì
Phase 5:   Validation & Safety   → enforce agent không được làm gì
Phase 6.1: Logging & Tracing     → QUAN SÁT tất cả ở trên đang hoạt động ra sao
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Phase 6.2: Evaluation & Metrics  → ĐÁNH GIÁ từ dữ liệu observability
Phase 6.3: CI/CD Integration     → TỰ ĐỘNG HÓA quyết định từ đánh giá
```

Evaluation & Metrics **xây trên nền tảng** của Logging & Tracing (Phase 6.1):
- Không có traces → không có data để đánh giá
- Không có token/latency metrics → không thể tính readiness scores
- Không có cost data → không thể xây dựng Pareto frontiers
- Không có versioned snapshots → không thể phát hiện regressions

Đồng thời, Evaluation & Metrics là **input thiết yếu** cho CI/CD Integration (Phase 6.3):
- Không có readiness scores → không có tiêu chí cho quality gates
- Không có regression detection → CI không biết khi nào block deployment
- Không có Pareto analysis → không có cơ sở chọn pipeline tối ưu

> "We target the hypothesis that higher textual quality does not necessarily maximize utility once cost, latency, groundedness, and policy constraints are considered."
> — LLM Readiness Harness [arxiv:2603.27355](https://arxiv.org/abs/2603.27355)

---

## 3. Readiness Scores — Multi-dimensional Scoring

### Vấn đề cốt lõi: "Ready to ship" nghĩa là gì?

Trong traditional software, "ready to ship" = tất cả tests pass. Nhưng với LLM systems, khái niệm này phức tạp hơn nhiều vì:
- Quality là spectrum, không phải binary
- Cost và latency là constraints, không chỉ metrics
- Policy compliance là hard gate, không có compromise
- Các dimensions **xung đột** với nhau (high quality ≠ low cost)

### LLM Readiness Harness: Readiness Score Formula

LLM Readiness Harness [arxiv:2603.27355](https://arxiv.org/abs/2603.27355) định nghĩa **readiness score** — một composite metric tổng hợp nhiều dimensions:

```
Readiness Score:

  R = Σ(w_i × m_i) / Σ(w_i)
      i∈P               i∈P

  Trong đó:
    w_i = weight cho dimension i (scenario-specific)
    m_i = metric value cho dimension i (normalized to [0,1])
    P   = tập hợp các metrics THỰC SỰ CÓ trong run
```

**Key design:** Dùng P (present metrics) thay vì tất cả dimensions → xử lý graceful khi một số metrics không applicable hoặc không available.

### 6 Dimensions

| Dimension | Mô tả | Loại | Ví dụ |
|-----------|--------|------|-------|
| `workflow_success` | Task hoàn thành đúng không? | Quality | Routing đúng queue |
| `policy_compliance` | Có vi phạm rules không? | Safety (hard gate) | Không hỏi password user |
| `faithfulness` | Response có grounded trong context không? | Quality | Câu trả lời dựa trên retrieved docs |
| `retrieval_hit_rate` | Retrieval có tìm đúng docs không? | Quality | BEIR hit@k |
| `cost` | Chi phí mỗi request | Efficiency | $0.0075/run |
| `p95_latency` | Latency worst-case | Performance | 3600ms |

### Normalization

> "All scalar metrics are normalized to the [0,1] range. Rate-based signals (e.g., faithfulness, retrieval hit@k, policy pass rates) are used directly; cost and latency are reported with their raw values and mapped to optional normalized scores when budgets or thresholds are configured."
> — LLM Readiness Harness

```
Normalization rules:

  Rate-based metrics (workflow_success, policy_compliance,
                      faithfulness, retrieval_hit_rate):
    → Dùng trực tiếp (đã là [0,1])

  Cost:
    → Raw value (e.g., $0.0075/run)
    → Normalized khi có budget threshold

  p95_latency:
    → Raw value (e.g., 3600ms)
    → Normalized khi có SLA threshold
```

### Policy Compliance là Hard Gate

```
QUAN TRỌNG: Policy compliance KHÔNG chỉ là một dimension trong score.

  Policy compliance = HARD GATE trong CI:
    → Nếu vi phạm policy → FAIL GATE
    → BẤT KỂ readiness score cao bao nhiêu

  Ví dụ:
    Pipeline A: readiness = 0.95, nhưng asks_for_password = true
    → FAIL. Không được deploy.

    Pipeline B: readiness = 0.72, policy_compliance = 1.0
    → PASS gate. Có thể deploy (nếu trên threshold).
```

### Per-task Scoping

Không phải mọi dimension đều applicable cho mọi task type:

| Task Type | Dimensions Included | Dimensions Excluded |
|-----------|-------------------|-------------------|
| BEIR retrieval (T3) | faithfulness, retrieval_hit@k, cost, SLA | workflow_success, policy_compliance |
| Ticket routing (T1/T2) | workflow_success, policy_compliance, faithfulness, cost, SLA | retrieval_hit@k |

> "This per-task scoping is explicit in exported artifacts so that cross-task score comparisons are made with awareness of which dimensions are active."
> — LLM Readiness Harness

---

## 4. Scenario-based Weighting — cost-first, risk-first, SLA-first

### Vấn đề: ai quyết định dimension nào quan trọng hơn?

Không có universal answer cho "dimension nào quan trọng nhất". Tùy thuộc **deployment scenario**:
- Startup bootstrap → cost quan trọng nhất
- Healthcare/finance → policy compliance và faithfulness quan trọng nhất
- Customer-facing API → latency quan trọng nhất

### Ba Deployment Scenarios

LLM Readiness Harness định nghĩa 3 scenarios với weight distributions khác nhau:

| Scenario | Workflow | Policy | Faithfulness | Retrieval | Cost | SLA |
|----------|----------|--------|--------------|-----------|------|-----|
| **cost-first** | 0.20 | 0.20 | 0.15 | 0.15 | **0.20** | 0.10 |
| **risk-first** | 0.15 | **0.25** | **0.20** | 0.15 | 0.10 | 0.15 |
| **SLA-first** | 0.20 | 0.15 | 0.15 | 0.10 | 0.10 | **0.30** |

**Key properties:**
- Weights sum to 1
- Weights cố định và published in code (auditability)
- Scenario weights KHÔNG thay đổi giữa các runs

### Phân tích scenarios

```
cost-first:
  → Ưu tiên tiết kiệm chi phí
  → Cost và workflow cùng 0.20 — cân bằng giữa "rẻ" và "đúng"
  → SLA chỉ 0.10 — chấp nhận chậm hơn nếu rẻ hơn
  → Use case: internal tools, batch processing, non-time-critical

risk-first:
  → Ưu tiên an toàn và chính xác
  → Policy = 0.25 (CAO NHẤT) — safety là ưu tiên số 1
  → Faithfulness = 0.20 — cần grounded, không hallucinate
  → Cost chỉ 0.10 — chấp nhận đắt hơn nếu an toàn hơn
  → Use case: healthcare, finance, legal, regulated industries

SLA-first:
  → Ưu tiên tốc độ response
  → SLA = 0.30 (CAO NHẤT) — latency là king
  → Cost chỉ 0.10 — chấp nhận đắt hơn nếu nhanh hơn
  → Use case: customer-facing APIs, real-time chat, interactive UX
```

### Ví dụ thực tế: FiQA dataset, SLA-first, k=5

| Model | Readiness | Faithfulness | p95 Latency | Cost/run |
|-------|-----------|-------------|-------------|----------|
| gpt-4.1-mini | **0.808** | **0.777** | ~3600ms | $0.0112 |
| gpt-4.1 | 0.782 | 0.665 | ~3500ms | $0.0112 |
| gpt-5.2 | 0.710 | 0.387 | **~9000ms** | $0.008 |

> Key finding: gpt-4.1-mini **vừa nhanh hơn, vừa tốt hơn, vừa rẻ hơn** gpt-5.2. Model lớn hơn ≠ tốt hơn khi đánh giá đa chiều.

Đây chính là minh chứng cho theme xuyên suốt: **small model + good harness > large model**.

> "Newer/larger model classes are not automatically superior under a fixed prompt+schema contract."
> — LLM Readiness Harness, Lessons Learned

---

## 5. Pareto Frontiers — Cost vs Quality Tradeoff

### Pareto Frontier là gì?

Pareto frontier = tập hợp các pipelines mà **không pipeline nào dominate cả về cost VÀ quality**. Một pipeline A dominates pipeline B khi A tốt hơn B ở MỌI dimension.

```
Pareto Frontier — Visualization:

                Quality ↑
                    │
                    │      ● gpt-4.1-mini k=3 (best bang-for-buck)
                    │    ●
                    │  ●     ● gpt-4.1 k=5
                    │          ● gpt-4.1-mini k=10
                    │               ● gpt-5.2 k=3 (expensive & slower)
                    └──────────────────────── Cost →

  Pipelines TRÊN frontier = non-dominated = candidates hợp lệ
  Pipelines DƯỚI frontier = dominated = loại bỏ
                            (tốn hơn HOẶC kém hơn hoặc CẢ HAI)
```

### LLM Readiness Harness: Cost-Utility Frontiers

> "Cost is estimated from model token usage using published API pricing."
> — LLM Readiness Harness

Paper tính Pareto frontiers **per scenario**, maximizing quality signals (faithfulness, retrieval hit@k) while minimizing cost và latency.

Ví dụ Pareto frontier trên SciFact dataset (trích từ paper):

| Scenario | Model | k | Score | Faithfulness | Hit@k | Cost ($) | p95 (ms) |
|----------|-------|---|-------|-------------|-------|----------|----------|
| SLA-first | gpt-4.1-mini | 3 | **0.860** | 0.727 | 0.817 | 0.0077 | 3475 |
| SLA-first | gpt-4.1 | 5 | 0.837 | **0.752** | 0.833 | 0.0114 | 3313 |
| SLA-first | gpt-4.1 | 3 | 0.814 | 0.501 | 0.850 | 0.0076 | **2722** |
| SLA-first | gpt-5.2 | 3 | 0.833 | 0.597 | 0.850 | 0.008 | 8075 |

**Key observations:**
- `gpt-4.1-mini k=3` có **highest readiness score** (0.860) với cost thấp nhất ($0.0077)
- `gpt-5.2 k=3` tuy readiness gần bằng (0.833) nhưng **latency gấp 2.3x** (8075ms vs 3475ms)
- Tăng `k` (retrieval depth) cải thiện hit@k nhưng tăng cost, không luôn cải thiện readiness

### Retrieval Depth là Operating Knob

```
Trade-off khi tăng k:

  k=3  → hit@k: 0.817  cost: $0.0077  latency: ~3400ms
  k=5  → hit@k: 0.833  cost: $0.0112  latency: ~3500ms  (cost +45%)
  k=10 → hit@k: 0.889  cost: $0.0200  latency: ~3700ms  (cost +160%)

  → Hit@k tăng liên tục khi k tăng
  → Nhưng cost tăng nhanh hơn quality
  → Dưới cost/SLA-weighted scoring, k lớn có thể GIẢM readiness!
```

### Meta-Harness: Pareto Frontier cho Harness Optimization

Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052) cũng sử dụng Pareto frontier, nhưng trên **accuracy vs context tokens**:

> "When multiple objectives are relevant (e.g., accuracy and context cost), we evaluate candidates under Pareto dominance and report the resulting frontier."
> — Meta-Harness

```
Meta-Harness Pareto Frontier (Online Text Classification):

                Accuracy ↑
                    │
                    │    ● Meta-Harness (best: +7.7 pts, 4× fewer tokens)
                    │  ●
                    │●       ● ACE (state-of-art baseline)
                    │            ● TTT-Discover
                    └──────────────────────── Context Tokens →

  Meta-Harness tìm được harness:
    - Accuracy cao hơn ACE 7.7 points
    - Dùng ÍT hơn 4× context tokens
    → Dominates ACE trên CẢ HAI dimensions!
```

---

## 6. Regression Detection — So sánh Versions

### Vấn đề: làm sao biết system đang tệ dần?

LLM systems có đặc tính **silent regression**:
- Model provider update weights → behavior thay đổi
- Prompt template thay đổi → downstream effects khó đoán
- Retrieval index update → quality shift
- Mọi thay đổi đều có thể gây regression mà không ai biết

### LLM Readiness Harness: Seeded Regression Variants

LLM Readiness Harness [arxiv:2603.27355](https://arxiv.org/abs/2603.27355) thiết kế **seeded regression variants** — các prompt variants CỐ Ý gây regression để test detection:

```
Regression Test Design:

  Baseline: prompt v1 (production)
  Variant 1: "bias" — shift routing behavior
  Variant 2: "policy" — remove safety constraints

  Chạy mỗi variant với sample_n=60, so sánh với baseline
  Dùng CI thresholds để quyết định pass/fail
```

### Kết quả regression detection (từ paper)

| Dataset | Variant | ΔWorkflow | ΔPolicy | ΔRouting | Δp95 (ms) | Gate |
|---------|---------|-----------|---------|----------|-----------|------|
| CS | bias | +0.03 | **-0.08** | +0.07 | -120 | **fail** |
| CS | policy | -0.27 | **-0.97** | +0.07 | -371 | **fail** |
| IT | bias | -0.03 | **-0.02** | -0.01 | -293 | **fail** |
| IT | policy | -0.33 | **-0.93** | +0.02 | +13 | **fail** |

**Key findings:**
- **Policy regression reliably triggers hard-gate failures** — ΔPolicy = -0.97 trên CS, -0.93 trên IT
- **Bias variant cũng fail gates** — dù deltas nhỏ hơn, vẫn vượt configured thresholds
- **Regression gates là high-leverage** — bắt được harmful variants mà aggregate quality metrics bỏ sót

> "Policy-hard constraints catch harmful prompt variants that would pass if we monitored only aggregate quality metrics."
> — LLM Readiness Harness, Lessons Learned

### VeRO: Git-based Versioning cho Regression Detection

VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480) tiếp cận regression detection từ góc độ **version control**:

```
VeRO Versioning Architecture:

  Git Worktree
  ├── Auto-commit hook: mỗi file change → Git commit
  │   → Tạo immutable trajectory
  │   → Diffs chỉ ra exactly what changed and when
  ├── GitControl tool: truy cập version history
  │   → Rollback khi score giảm
  │   → Diff inspection để hiểu regression
  └── Experiment Database
      ├── Per-sample scores
      ├── Errors
      ├── Agent rollouts
      └── Aggregate statistics

  Optimization Loop:
    1. Inspect: đọc traces, code, scores
    2. Hypothesize & Implement: LLM đề xuất edit
    3. Evaluate: chạy và đo score
    4. Compare: if score(τ_t+1) < score(τ_t) → ROLLBACK
    5. Iterate
```

> "All modifications to the target agent must be captured as discrete snapshots (e.g., Git commits), yielding the sequence A₀, A₁, ..., Aₜ. This enables rollback, diff inspection, and trajectory analysis."
> — VeRO

### Thiết kế Regression Detection cho Harness

```
Regression Detection Pipeline:

  1. BASELINE: chạy pipeline hiện tại trên regression test set
     → Thu thập: readiness score, policy pass, latency, cost

  2. CANDIDATE: chạy pipeline mới trên cùng test set
     → Thu thập: cùng metrics

  3. COMPARE: tính Δ cho mỗi dimension
     → ΔReadiness = candidate - baseline
     → ΔPolicy = candidate - baseline
     → ΔLatency = candidate - baseline

  4. GATE: kiểm tra thresholds
     → Nếu ΔPolicy < 0 → HARD FAIL (bất kể score)
     → Nếu ΔReadiness < -threshold → FAIL
     → Nếu ΔLatency > SLA_limit → FAIL
     → Else → PASS

  5. DECIDE: PROMOTE / HOLD / ROLLBACK
```

---

## 7. Benchmark Harnesses — TerminalBench, SWE-bench

### Evaluation Harness vs Agent Harness

Cần phân biệt 2 loại harness khác nhau:

| Loại | Mục đích | Ví dụ |
|------|----------|-------|
| **Agent Harness** | Bao quanh LLM để tạo agent hoạt động tốt | System prompt + tools + memory + hooks |
| **Evaluation Harness** | Đo lường hiệu suất của agent/pipeline | Benchmark suite + metrics + scoring |

> "An evaluation harness provides (1) a reproducible evaluation framework with versioned agent snapshots, budget-controlled evaluation, and structured execution traces, and (2) a benchmark suite of target agents and tasks with reference evaluation procedures."
> — VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480)

### TerminalBench

[TerminalBench](https://www.tbench.ai/) tests **multi-turn terminal workflows** — tasks that require:
- Building kernels
- Training ML models
- Configuring servers
- System administration tasks

Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052) đã chứng minh:

```
Meta-Harness trên TerminalBench-2:

  → Discovered harnesses SURPASS best hand-engineered baselines
  → Ranks #1 among ALL Haiku 4.5 agents
  → Harness tự động tìm được TỐT HƠN harness con người thiết kế

  Key: Meta-Harness dùng coding agent để search over harness code
       Agent đọc 82 files/iteration, tham chiếu 20+ prior candidates
       1 evaluation có thể tạo 10,000,000 tokens diagnostic info
```

### SWE-bench

SWE-bench tests **repository-level GitHub issue resolution**:
- Nhận GitHub issue description
- Phải tạo patch sửa lỗi trong repository thực
- Đánh giá bằng test suite

```
SWE-bench Evolution:

  Early 2024:  ~30% solve rate (best agents)
  Late 2024:   ~50% solve rate
  Early 2025:  ~70% solve rate
  Mid 2025:    ~80%+ solve rate

  → Eval saturation problem: khi benchmark trở nên "dễ",
    cần benchmarks mới khó hơn (SWE-bench Verified, SWE-bench Multilingual)
```

> Cursor — Composer 2 đạt 73.7% trên SWE-bench Multilingual thông qua **model-harness co-training** — train model TRONG harness thay vì train riêng.
> — [arxiv:2603.24477](https://arxiv.org/abs/2603.24477)

### VeRO Benchmark Suite

VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480) định nghĩa benchmark suite đa dạng:

| Task | Domain | Đo gì |
|------|--------|-------|
| MATH | Math reasoning | Giải toán IMO-level |
| TAU-Bench Retail | Tool use | Sử dụng tools đúng cách |
| GAIA | Multi-step reasoning | Reasoning nhiều bước |
| SimpleQA | Factual QA | Trả lời chính xác |
| GPQA | Science QA | Kiến thức khoa học |

**Key finding từ VeRO:**

| Config | Avg Score | Observation |
|--------|-----------|-------------|
| Baseline (initial) | 0.50 | Trước optimization |
| Claude Code Pure | 0.53 | Không có VERO harness |
| VERO Default | **0.61** | Với full harness |

→ **Full harness yields 8% gain** over no-harness (Claude Code Pure). VERO proves: harness IS necessary.

### LangChain: Harness Change = Ranking Change

> Chỉ đổi harness (cùng model, cùng data): ngoài **Top 30** → **Top 5** trên TerminalBench 2.0
> — [LangChain — Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/)

Đây là minh chứng mạnh mẽ nhất cho theme **harness matters more than model**.

### Eval Saturation Problem

```
Vấn đề với benchmarks:

  1. Benchmarks có "vòng đời" — ban đầu khó, dần trở nên dễ
  2. Khi majority solve rate > 80% → benchmark mất giá trị phân biệt
  3. Overfitting risk: optimize cho benchmark ≠ improve thực tế
  4. Cần liên tục tạo benchmarks mới, khó hơn

  Giải pháp:
  - SWE-bench → SWE-bench Verified → SWE-bench Multilingual
  - TerminalBench → TerminalBench-2
  - Task-specific evaluation (LLM Readiness Harness approach)
  - Agent optimize agent (VeRO approach)
```

---

## 8. Thiết kế Evaluation cho Harness

### Evaluation Pipeline Architecture

```
┌─────────────────────────────────────────────────────────┐
│                 Evaluation Pipeline                      │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Dataset     │  │   Runner     │  │   Scorer     │  │
│  │   Manager     │  │   (Batch)    │  │   (Metrics)  │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  │
│         │                  │                  │          │
│         ▼                  ▼                  ▼          │
│  ┌──────────────────────────────────────────────────┐    │
│  │         Experiment Database                      │    │
│  │  ┌───────────┐ ┌────────────┐ ┌──────────────┐   │    │
│  │  │Per-sample │ │ Aggregate  │ │  Versioned   │   │    │
│  │  │ scores    │ │ statistics │ │  snapshots   │   │    │
│  │  └─────┬─────┘ └─────┬──────┘ └──────┬───────┘   │    │
│  └────────┼──────────────┼───────────────┼───────────┘    │
│           └──────────────┼───────────────┘               │
│                          ▼                               │
│  ┌──────────────────────────────────────────────────┐    │
│  │         Analysis & Decision                      │    │
│  │  ┌───────────┐ ┌────────────┐ ┌──────────────┐   │    │
│  │  │ Readiness │ │  Pareto    │ │  Regression  │   │    │
│  │  │  Scores   │ │ Frontiers  │ │  Detection   │   │    │
│  │  └───────────┘ └────────────┘ └──────────────┘   │    │
│  └──────────────────────┬───────────────────────────┘    │
└─────────────────────────┼────────────────────────────────┘
                          ▼
               ┌──────────────────┐
               │   CI Quality     │
               │     Gates        │
               │ (Phase 6.3)      │
               └──────────────────┘
```

### VeRO Pattern: 5 Core Abstractions

VeRO định nghĩa 5 abstractions cho evaluation infrastructure:

| Abstraction | Tools | Hooks | Chức năng |
|-------------|-------|-------|-----------|
| **Git Worktree** | GitControl | Auto-commit | Version control, rollback, trajectory |
| **Dataset** | DatasetViewer | Access control | Train/val/test splits, permission |
| **Filesystem** | FileTools | Pattern-based ACL | Read/write restrictions |
| **Experiment Database** | ExperimentViewer | Audit trails | Traces, scores, rollouts |
| **Evaluator** | ExperimentRunner | Budget enforcement | Execute & score agents |

> "Hooks provide standardization. Different optimizers may use different tools. However, VERO operates below the tool layer, ensuring consistent behavior regardless of interfaces."
> — VeRO

### Checklist thiết kế

```
□ Multi-dimensional scoring (không chỉ 1 metric)
□ Scenario-based weights (cost-first, risk-first, SLA-first)
□ Policy compliance là hard gate (vi phạm = fail bất kể score)
□ Per-task scoping (không apply metrics không liên quan)
□ Pareto frontier analysis (identify non-dominated pipelines)
□ Seeded regression variants (test detection capability)
□ CI threshold-based gates (automated pass/fail)
□ Versioned snapshots (Git-based, rollback-capable)
□ Budget-controlled evaluation (prevent compute advantage)
□ Structured execution traces (per-sample scores, not just aggregate)
□ Reproducible runs (fixed seeds, dependency locking)
□ Exported artifacts (CSV/JSON/LaTeX from same run manifests)
```

---

## 9. Anti-patterns

### ❌ Anti-pattern 1: Dùng single metric để đánh giá

```
# SAI: Chỉ nhìn accuracy
accuracy = correct / total  # 0.85 — looks great!
# → Nhưng p95 latency = 15s, cost = $0.50/request, policy violations = 3

# ĐÚNG: Multi-dimensional readiness score
readiness = {
    "workflow_success": 0.85,
    "policy_compliance": 0.70,  # ← VẤN ĐỀ!
    "faithfulness": 0.90,
    "cost": 0.50,               # ← ĐĂNG!
    "p95_latency": 15000,       # ← CHẬM!
}
# → Readiness score thấp hơn expected vì nhiều dimensions kém
```

**Hậu quả:** Deploy model "tốt nhất" theo accuracy, nhưng thực tế vi phạm policy, đắt, và chậm.

### ❌ Anti-pattern 2: Không có scenario-specific weighting

```
# SAI: Dùng cùng weights cho mọi scenario
weights = {"quality": 0.5, "cost": 0.25, "latency": 0.25}
# → Healthcare và chatbot dùng cùng formula → sai lầm

# ĐÚNG: Scenario-specific weights
if scenario == "healthcare":
    weights = {"policy": 0.25, "faithfulness": 0.20, ...}  # risk-first
elif scenario == "chatbot":
    weights = {"sla": 0.30, "workflow": 0.20, ...}         # SLA-first
elif scenario == "batch":
    weights = {"cost": 0.20, "workflow": 0.20, ...}        # cost-first
```

**Hậu quả:** Pipeline tối ưu cho chatbot bị deploy vào healthcare (thiếu safety), hoặc pipeline healthcare bị deploy vào chatbot (quá chậm).

### ❌ Anti-pattern 3: Không test regressions trước deploy

```
# SAI: Deploy prompt mới mà không so sánh với baseline
new_prompt = "You are a helpful assistant. Always be polite..."
deploy(new_prompt)  # YOLO!

# ĐÚNG: Chạy regression test trước deploy
baseline_scores = evaluate(current_prompt, regression_set)
candidate_scores = evaluate(new_prompt, regression_set)
deltas = compare(candidate_scores, baseline_scores)

if deltas["policy"] < 0:
    reject("Policy regression detected!")
elif deltas["readiness"] < -threshold:
    reject("Readiness regression detected!")
else:
    approve("Safe to deploy")
```

**Hậu quả:** Prompt mới gây policy violation trên 97% test cases (ΔPolicy = -0.97), nhưng không ai biết cho đến khi user report.

### ❌ Anti-pattern 4: Assume model mới tự động tốt hơn

```
# SAI: Upgrade lên model mới nhất vì "chắc nó tốt hơn"
model = "gpt-5.2"  # mới nhất = tốt nhất, right?

# ĐÚNG: Benchmark trước khi switch
results_mini = evaluate("gpt-4.1-mini", test_set, scenario="sla-first")
results_5_2  = evaluate("gpt-5.2",      test_set, scenario="sla-first")

# FiQA results:
# gpt-4.1-mini: readiness=0.808, faith=0.777, p95=3600ms
# gpt-5.2:      readiness=0.710, faith=0.387, p95=9000ms
# → gpt-4.1-mini BETTER on ALL dimensions!
```

**Hậu quả:** Trả tiền gấp đôi cho model chậm hơn 2.5× và kém hơn ở faithfulness. "We hypothesize that gpt-5.2 may synthesize and paraphrase retrieved passages more aggressively rather than grounding answers close to the source text." — LLM Readiness Harness

### ❌ Anti-pattern 5: Chỉ dùng aggregate metrics, bỏ per-sample scores

```
# SAI: Chỉ lưu aggregate
metrics = {"avg_score": 0.82, "total_cost": 5.2}

# ĐÚNG: Lưu per-sample scores trong Experiment Database
# Vì: cần trace individual failures để debug
# Vì: aggregate che giấu bimodal distributions
# Vì: optimizer cần per-sample feedback để improve
```

**Hậu quả:** Avg score 0.82 nhưng 10% samples score = 0 → bimodal distribution. Không thể biết PATTERN nào gây failure nếu không có per-sample data.

> "The ExperimentViewer exposes per-sample scores, errors, agent rollouts, and aggregate statistics — providing structured feedback while maintaining audit trails."
> — VeRO

---

## 10. Nguồn tham khảo

### Papers

| Source | Nội dung |
|---|---|
| LLM Readiness Harness [arxiv:2603.27355](https://arxiv.org/abs/2603.27355) | Readiness scoring formula, 6 dimensions, scenario-based weighting (cost/risk/SLA-first), Pareto frontiers, regression detection với seeded variants, CI quality gates |
| VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480) | Evaluation harness architecture: Git-based versioning, auto-commit hooks, budget-controlled evaluation, Experiment Database, 5 core abstractions, benchmark suite (MATH, GAIA, TAU-Bench, SimpleQA, GPQA) |
| Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052) | Harness search qua Pareto frontier (accuracy vs context tokens), #1 on TerminalBench-2 among Haiku 4.5 agents, +7.7 points over ACE with 4× fewer tokens |

### Thực hành

| Source | Nội dung |
|---|---|
| [Anthropic — Demystifying Evals](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | Phân biệt evaluation harness vs agent harness; thiết kế eval suites; evaluation best practices |
| [LangChain — Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) | Chỉ thay harness: ngoài Top 30 → Top 5; harness matters more than model |
| [Terminal-Bench](https://www.tbench.ai/) | Multi-turn terminal workflow benchmark; TerminalBench-2 là frontier cho agentic coding evaluation |
| [SWE-bench](https://www.swebench.com/) | Repository-level GitHub issue resolution; eval saturation từ 30% đến 80%+; variants: Verified, Multilingual |
| [Cursor — Composer 2](https://arxiv.org/abs/2603.24477) | Model-harness co-training → 73.7 SWE-bench Multilingual; train model TRONG harness |

---

## Tiếp theo

- **Phase 6.3: CI/CD Integration** → Quality gates, prompt version tracking, A/B testing, drift detection, garbage collection agents
- **Phase 7: Long-running** → Sprint-based execution, context resets, checkpoint & resume, self-improvement

---

*Research compiled April 2026 từ: LLM Readiness Harness · VeRO (Scale AI) · Meta-Harness (Stanford) · Anthropic · LangChain · Terminal-Bench · SWE-bench · Cursor*
