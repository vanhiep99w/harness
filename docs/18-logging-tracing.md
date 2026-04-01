# Logging & Tracing — Biết chuyện gì đang xảy ra bên trong harness

> **Phase 6.1** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Observability & CI/CD** — "Biết chuyện gì đang xảy ra"
>
> Nguồn: LLM Readiness Harness [arxiv:2603.27355](https://arxiv.org/abs/2603.27355), VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480), Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), [OpenAI — Harness Engineering](https://openai.com/index/harness-engineering/), [Louis Bouchard — The Missing Layer](https://www.louisbouchard.ai/harness-engineering/), [OpenTelemetry — GenAI Semantic Conventions](https://opentelemetry.io/blog/2024/llm-observability/), [OpenTelemetry — AI Agent Observability](https://opentelemetry.io/blog/2025/ai-agent-observability/), [LangChain — Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/)

---

## Mục lục

1. [Logging & Tracing là gì?](#1-logging--tracing-là-gì)
2. [Tại sao Logging & Tracing là Phase 6.1?](#2-tại-sao-logging--tracing-là-phase-61)
3. [Execution Traces — Raw vs Summarized](#3-execution-traces--raw-vs-summarized)
4. [OpenTelemetry Integration — Spans cho LLM Agent](#4-opentelemetry-integration--spans-cho-llm-agent)
5. [GenAI Semantic Conventions — Chuẩn hóa telemetry](#5-genai-semantic-conventions--chuẩn-hóa-telemetry)
6. [Token Consumption Monitoring](#6-token-consumption-monitoring)
7. [Latency Tracking (p50, p95)](#7-latency-tracking-p50-p95)
8. [Cost Tracking Per Request/Session](#8-cost-tracking-per-requestsession)
9. [Thiết kế Observability cho Harness](#9-thiết-kế-observability-cho-harness)
10. [Anti-patterns](#10-anti-patterns)
11. [Nguồn tham khảo](#11-nguồn-tham-khảo)

---

## 1. Logging & Tracing là gì?

### Định nghĩa

> **Logging & Tracing** = hệ thống thu thập, cấu trúc hóa, và lưu trữ mọi thông tin về **quá trình thực thi** của agent — bao gồm execution traces, token usage, latency, cost, và error states — nhằm phục vụ debugging, optimization, và deployment decisions.

### Core insight

> "More logs, traces, and replayability. Prompting is the easiest part."
> — Louis Bouchard, The Missing Layer

Trong traditional software, observability đã là best practice. Nhưng với LLM agents, observability QUAN TRỌNG HƠN BỘI PHẦN vì:

1. **Non-deterministic behavior** — cùng input, khác output → cần trace để hiểu TẠI SAO
2. **Multi-step reasoning** — agent loop chạy nhiều bước, mỗi bước gọi tool/LLM khác nhau → cần biết bước nào fail
3. **Cost explosion** — mỗi LLM call tốn tiền, mỗi token đều có giá → cần track để không phá sản
4. **Silent regressions** — model update, prompt thay đổi, behavior drift → không có metrics thì không biết

```
VẤN ĐỀ CỐT LÕI: LLM Agent = Black Box

Không có observability:
  → "Agent cho kết quả sai" — nhưng tại sao? Bước nào?
  → "Chi phí tháng này tăng 300%" — nhưng do đâu?
  → "Latency tăng đột biến" — bottleneck ở retrieval hay generation?
  → "Model mới perform kém hơn" — nhưng kém ở dimension nào?

CÓ observability:
  → Trace chỉ ra: retrieval trả về doc không liên quan ở bước 3
  → Metrics cho thấy: prompt template mới tốn gấp 2x tokens
  → Dashboard báo: p95 latency tăng do reranker mới
  → Readiness score so sánh: model A tốt hơn B ở faithfulness, nhưng chậm hơn 3x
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
│  │    ┌──────────────────────────────────┐    │   │
│  │    │ 6.1 LOGGING & TRACING  ◀━━ HERE │    │   │
│  │    │     • Execution traces           │    │   │
│  │    │     • OpenTelemetry spans        │    │   │
│  │    │     • Token monitoring           │    │   │
│  │    │     • Latency tracking           │    │   │
│  │    │     • Cost tracking              │    │   │
│  │    └──────────────────────────────────┘    │   │
│  │    6.2 Evaluation & Metrics               │   │
│  │    6.3 CI/CD Integration                  │   │
│  └───────────────────────────────────────────┘   │
│                                                  │
│          ┌──────────────────────┐                │
│          │   🧠 LLM (weights)  │                │
│          └──────────────────────┘                │
└──────────────────────────────────────────────────┘
```

---

## 2. Tại sao Logging & Tracing là Phase 6.1?

### Prerequisite chain

```
Phase 1-2: Context Engineering   → biết agent nhìn thấy gì
Phase 3:   Control Flow          → biết agent chạy như thế nào
Phase 4:   Tools & Permissions   → biết agent làm được gì
Phase 5:   Validation & Safety   → enforce agent không được làm gì
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Phase 6.1: Logging & Tracing     → QUAN SÁT tất cả ở trên đang hoạt động ra sao
Phase 6.2: Evaluation & Metrics  → ĐÁNH GIÁ từ dữ liệu observability
Phase 6.3: CI/CD Integration     → TỰ ĐỘNG HÓA quyết định từ đánh giá
```

Logging & Tracing là **nền tảng** cho toàn bộ Observability layer:
- Không có traces → không thể đánh giá (Phase 6.2)
- Không có metrics → không thể tạo quality gates (Phase 6.3)
- Không có cost data → không thể tính Pareto frontiers

> "Production teams struggle to apply release-engineering rigor to LLM and RAG systems. Evaluation, observability, and quality gates are often ad hoc, leading to silent regressions, unpredictable cost, and policy violations."
> — LLM Readiness Harness [arxiv:2603.27355](https://arxiv.org/abs/2603.27355)

---

## 3. Execution Traces — Raw vs Summarized

### Vấn đề cốt lõi: nên giữ bao nhiêu chi tiết?

Khi agent chạy, mỗi bước tạo ra execution trace. Câu hỏi quan trọng: **lưu raw trace hay chỉ summarized?**

| Loại | Nội dung | Ưu điểm | Nhược điểm |
|------|----------|---------|------------|
| **Raw traces** | Full prompt, response, tool calls, intermediate reasoning | Debug chính xác; reproducible; training data | Tốn storage; privacy risks; overwhelming |
| **Summarized traces** | Aggregate scores, error counts, latency stats | Compact; fast query; dashboard-friendly | Mất detail; không debug được edge cases |

### Meta-Harness: Raw traces là thiết yếu

> "Compressed feedback often removes the information needed to trace downstream failures to earlier harness decisions."
> — Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052)

Meta-Harness (Stanford) chứng minh rằng **full history qua filesystem** hiệu quả hơn compressed summaries:

```
Meta-Harness search loop:

1. Agent đọc filesystem chứa TẤT CẢ prior candidates:
   - Source code
   - Evaluation scores
   - Execution traces (raw)

2. Proposer đọc median 82 files mỗi iteration
   → Tham chiếu 20+ prior candidates per step

3. Một evaluation có thể tạo ra 10,000,000 tokens diagnostic info
   → Gấp 1000x feedback budget của text optimizers trước đó
```

**Key insight:** Khi optimize harness, cần **selective diagnosis** từ raw traces, không chỉ aggregate scores. Proposer tự quyết định đọc gì, kiểm tra gì — thông qua `grep` và `cat` trên filesystem thay vì nhồi tất cả vào prompt.

### VeRO: Structured Execution Traces

VeRO (Scale AI) định nghĩa **structured traces** cho agent optimization:

```
Execution trace τ_t = { (x_j, o_j, e_j) } cho mỗi run:

  x_j = input (task instance)
  o_j = output (final response + execution trace)
       └─ tool calls
       └─ intermediate reasoning steps
  e_j = score (evaluation result)
```

> "The observation function f specifies which aspects of the optimization history are exposed to the optimizer. This includes: which past agent versions are visible, how much trace detail is provided (full execution logs vs. summary statistics), and whether raw samples or only aggregate metrics are accessible."
> — VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480)

VeRO lưu traces trong **Experiment Database** với per-sample scores, errors, agent rollouts, và aggregate statistics — cung cấp structured feedback cho optimizer.

### Thiết kế thực tế: Layered Trace Storage

```
Layer 1: Raw Traces (full detail)
  ├── Prompt text (hashed/redacted cho production)
  ├── Tool calls + responses
  ├── Intermediate reasoning steps
  ├── Error messages + stack traces
  └── Retention: 7-30 ngày

Layer 2: Structured Traces (queryable)
  ├── Span tree (parent-child relationships)
  ├── Attributes (model, tokens, latency, cost)
  ├── Events (errors, warnings, state changes)
  └── Retention: 90 ngày

Layer 3: Aggregate Metrics (dashboards)
  ├── p50/p95 latency per endpoint
  ├── Token usage per model/session
  ├── Cost per request/day/week
  ├── Error rates by type
  └── Retention: 1 năm+
```

---

## 4. OpenTelemetry Integration — Spans cho LLM Agent

### Tại sao OpenTelemetry?

OpenTelemetry (OTel) là **standard mở** cho distributed tracing, đã được adopt rộng rãi trong microservices. Với LLM agents, OTel cung cấp:

1. **Vendor-neutral** — cùng format telemetry, bất kể LLM provider nào (OpenAI, Anthropic, self-hosted)
2. **Distributed tracing** — trace xuyên suốt từ user request → retrieval → generation → response
3. **Standard ecosystem** — Jaeger, Prometheus, Grafana, Datadog, Honeycomb đều support

### LLM Readiness Harness: OTel Schema

LLM Readiness Harness [arxiv:2603.27355](https://arxiv.org/abs/2603.27355) định nghĩa bộ spans chuẩn cho LLM/RAG applications:

| Span | Purpose | Key Attributes |
|------|---------|----------------|
| `infer` | Root span cho inference request | `run_id`, `dataset_id`, `pipeline_version`, `scenario`, `latency_ms`, `tokens_in`, `tokens_out`, `cost_usd_est` |
| `route.classify` | Route label prediction | `ticket_id` (hashed), `dataset_id`, `predicted_label`, `confidence`, `latency_ms` |
| `rag.retrieve` | Retrieval step | `top_k`, `index_id`, `retrieved_doc_ids`, `latency_ms` |
| `rag.generate` | LLM generation | `model_id`, `provider`, `cache_hit`, `latency_ms` |
| `validate.policy` | Policy checks | `pass`, `violation_types`, `latency_ms` |
| `respond.finalize` | Escalation decision | `ticket_id` (hashed), `should_escalate`, `latency_ms` |

> "The observability layer creates spans for routing, retrieval, generation, and policy validation, enabling posthoc debugging of regressions."
> — LLM Readiness Harness

### Trace Structure cho Agent Loop

```
Root Span: "agent.session"
├── "agent.turn" (repeat per turn)
│   ├── "context.prepare"
│   │   ├── "memory.retrieve"
│   │   ├── "rag.retrieve"
│   │   │   ├── "vector_db.query"
│   │   │   └── "reranker.score"
│   │   └── "context.compress"
│   ├── "llm.generate"
│   │   ├── gen_ai.system = "anthropic"
│   │   ├── gen_ai.request.model = "claude-sonnet-4-20250514"
│   │   ├── gen_ai.usage.input_tokens = 4200
│   │   ├── gen_ai.usage.output_tokens = 850
│   │   └── latency_ms = 2340
│   ├── "tool.execute" (0..N per turn)
│   │   ├── tool.name = "bash"
│   │   ├── tool.status = "success"
│   │   └── latency_ms = 120
│   └── "validation.check"
│       ├── "policy.verify"
│       └── "safety.gate"
└── "agent.finalize"
    ├── total_turns = 5
    ├── total_tokens = 28500
    └── total_cost_usd = 0.42
```

### Python Implementation Pattern

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

# Setup
provider = TracerProvider(resource=Resource.create({
    "service.name": "agent-harness",
    "service.version": "1.0.0",
}))
provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter()))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("agent-harness")

# Instrument agent loop
def agent_turn(query: str):
    with tracer.start_as_current_span("agent.turn") as span:
        span.set_attribute("agent.query", query)

        # Retrieval
        with tracer.start_as_current_span("rag.retrieve") as ret_span:
            docs = retriever.invoke(query)
            ret_span.set_attribute("retriever.top_k", 5)
            ret_span.set_attribute("retriever.docs_count", len(docs))
            ret_span.set_attribute("retriever.latency_ms", elapsed_ms)

        # Generation
        with tracer.start_as_current_span("llm.generate") as gen_span:
            response = llm.invoke(prompt)
            gen_span.set_attribute("gen_ai.system", "anthropic")
            gen_span.set_attribute("gen_ai.request.model", "claude-sonnet-4-20250514")
            gen_span.set_attribute("gen_ai.usage.input_tokens", input_tokens)
            gen_span.set_attribute("gen_ai.usage.output_tokens", output_tokens)

        # Validation
        with tracer.start_as_current_span("validation.check") as val_span:
            result = policy_check(response)
            val_span.set_attribute("policy.pass", result.passed)
```

---

## 5. GenAI Semantic Conventions — Chuẩn hóa telemetry

### Vấn đề: mỗi framework format khác nhau

Trước GenAI Semantic Conventions, mỗi observability tool dùng attribute names riêng:
- Traceloop: `traceloop.span.kind`, `traceloop.entity.name`
- Langtrace: `langtrace.service.name`
- Custom: `llm.model`, `llm.tokens`, ...

→ Không thể so sánh, không thể migrate giữa tools

### OpenTelemetry GenAI Semantic Conventions

OpenTelemetry đã standardize namespace `gen_ai.*` cho tất cả GenAI operations:

| Attribute | Mô tả | Ví dụ |
|-----------|--------|-------|
| `gen_ai.system` | Provider đang dùng | `openai`, `anthropic`, `azure` |
| `gen_ai.request.model` | Model được request | `gpt-4o`, `claude-sonnet-4-20250514` |
| `gen_ai.response.model` | Model thực tế trả response | `gpt-4o-2024-08-06` |
| `gen_ai.request.max_tokens` | Max tokens requested | `1024` |
| `gen_ai.request.temperature` | Temperature setting | `0.7` |
| `gen_ai.usage.input_tokens` | Input tokens consumed | `4200` |
| `gen_ai.usage.output_tokens` | Output tokens generated | `850` |
| `gen_ai.response.finish_reasons` | Lý do dừng generate | `["stop"]`, `["length"]` |

### AI Agent Semantic Conventions

Ngoài model-level, OpenTelemetry đang phát triển **agent-level conventions**:

> "As AI Agents become increasingly sophisticated, observability will play a fundamental role in ensuring their reliability, efficiency, and trustworthiness."
> — OpenTelemetry GenAI SIG, 2025

Hai level convention đang được phát triển:

```
1. Agent Application Semantic Convention
   → Chuẩn hóa cách trace agent behavior
   → Dựa trên Google AI Agent Whitepaper

2. Agent Framework Semantic Convention
   → Chuẩn hóa telemetry từ frameworks (CrewAI, LangGraph, AutoGen, etc.)
   → Cho phép vendor-specific extensions trên nền common standard
```

### Instrumentation Approaches

| Approach | Mô tả | Ưu điểm | Nhược điểm |
|----------|--------|---------|------------|
| **Baked-in** | Framework tự emit OTel spans | Zero-config; out-of-box | Coupled; khó customize |
| **External instrumentation** | OTel library riêng | Decoupled; flexible | Thêm dependency; config phức tạp |
| **Manual** | Dev tự tạo spans | Full control | Tốn effort; dễ miss spans |

**Recommendation:** Dùng **auto-instrumentation** cho LLM calls (OpenLIT, Traceloop), kết hợp **manual spans** cho business logic riêng của harness (context preparation, tool routing, policy checks).

---

## 6. Token Consumption Monitoring

### Tại sao phải track tokens?

Token là **đơn vị chi phí** của LLM agents:
- Mỗi input token có giá
- Mỗi output token có giá (thường đắt hơn 3-4x input)
- Context window có giới hạn → token usage ảnh hưởng cả performance và cost

### Metrics cần track

| Metric | Type | Mô tả |
|--------|------|--------|
| `gen_ai.client.token.usage` | Histogram | Phân phối token usage per request |
| `tokens_in_total` | Counter | Tổng input tokens theo thời gian |
| `tokens_out_total` | Counter | Tổng output tokens theo thời gian |
| `tokens_per_session` | Gauge | Tokens used trong session hiện tại |
| `context_utilization` | Gauge | % context window đã dùng |

### Alerts

| Condition | Nguyên nhân có thể | Action |
|-----------|---------------------|--------|
| `tokens_out` spike đột ngột | Prompt injection; runaway generation | Kill session; review prompt |
| `context_utilization > 80%` | Context window sắp đầy | Trigger context compression |
| `tokens_in` tăng liên tục qua sessions | Memory/RAG bloat | Review retrieval logic |
| `finish_reason = "length"` tăng | Responses bị truncate | Tăng max_tokens hoặc optimize prompt |

### LLM Readiness Harness: Token trong Readiness Score

LLM Readiness Harness tích hợp token/cost vào readiness scoring:

```
Readiness Score R = Σ(w_i × m_i) / Σ(w_i)

Trong đó cost là 1 trong 6 dimensions:
  - workflow_success
  - policy_compliance
  - faithfulness (groundedness)
  - retrieval_hit_rate
  - cost            ← token-driven
  - p95_latency     ← partially token-driven
```

> "Higher textual quality does not necessarily maximize utility once cost, latency, groundedness, and policy constraints are considered."
> — LLM Readiness Harness

---

## 7. Latency Tracking (p50, p95)

### Tại sao p95, không chỉ average?

Average latency che giấu tail latency. Trong LLM agents:
- **p50** = trải nghiệm typical user
- **p95** = worst-case cho 1/20 requests → đây mới là latency mà users phàn nàn
- **p99** = tail latency cực đoan → quan trọng cho SLA

### Latency Breakdown trong Agent Pipeline

```
Total Request Latency
├── Context Preparation    (~100-500ms)
│   ├── Memory retrieval   (~50-200ms)
│   ├── RAG retrieval      (~100-1000ms)
│   │   ├── Vector search  (~20-100ms)
│   │   └── Reranking      (~50-500ms)
│   └── Context assembly   (~10-50ms)
├── LLM Generation         (~500-10000ms)  ← BOTTLENECK
│   ├── Time to first token (~200-2000ms)
│   └── Token streaming     (~300-8000ms)
├── Tool Execution         (~50-5000ms)
│   ├── Code execution     (~50-2000ms)
│   └── API calls          (~100-3000ms)
└── Validation             (~10-200ms)
    ├── Policy check       (~10-100ms)
    └── Safety gate        (~10-100ms)
```

### LLM Readiness Harness: Latency-Utility Frontiers

Paper chứng minh rằng **latency và quality không tỷ lệ thuận**:

| Model | Readiness Score | p95 Latency | Observation |
|-------|----------------|-------------|-------------|
| gpt-4.1-mini | 0.808 | ~3600ms | Best readiness + best latency |
| gpt-4.1 | 0.782 | ~3500ms | Slightly lower, similar speed |
| gpt-5.2 | 0.710 | ~9000ms | Lower quality, 2.5x SLOWER |

> Key finding: gpt-4.1-mini **vừa nhanh hơn, vừa tốt hơn** gpt-5.2 trên FiQA dataset dưới SLA-first scenario. Model lớn hơn ≠ tốt hơn khi tính đến latency constraints.

### SLA-weighted Scoring

LLM Readiness Harness dùng scenario weights để balance latency vs quality:

| Scenario | Workflow | Policy | Faithfulness | Retrieval | Cost | **SLA** |
|----------|----------|--------|--------------|-----------|------|---------|
| cost-first | 0.20 | 0.20 | 0.15 | 0.15 | 0.20 | 0.10 |
| risk-first | 0.15 | 0.25 | 0.20 | 0.15 | 0.10 | 0.15 |
| SLA-first | 0.20 | 0.15 | 0.15 | 0.10 | 0.10 | **0.30** |

Khi SLA-first, latency chiếm 30% weight → model chậm bị penalty nặng, thậm chí dù quality cao hơn.

---

## 8. Cost Tracking Per Request/Session

### Cost Model cho LLM Agent

```
Cost per request = C_input + C_output + C_tools + C_infra

C_input  = input_tokens × price_per_input_token
C_output = output_tokens × price_per_output_token
C_tools  = Σ(tool_call_cost)  # API calls, compute, etc.
C_infra  = amortized infrastructure cost (vector DB, storage, etc.)
```

### Metrics

| Metric | Granularity | Mô tả |
|--------|-------------|--------|
| `cost_usd_per_request` | Per request | Chi phí mỗi inference request |
| `cost_usd_per_session` | Per session | Tổng chi phí cho session (nhiều turns) |
| `cost_usd_per_day` | Daily aggregate | Chi phí ngày, dùng cho budgeting |
| `cost_usd_per_model` | Per model | So sánh chi phí giữa các models |

### LLM Readiness Harness: Cost-Utility Frontiers

> "Cost is estimated from model token usage using published API pricing."
> — LLM Readiness Harness

Paper tính **Pareto frontiers** — tập hợp pipelines mà không pipeline nào dominate cả về cost VÀ quality:

```
Pareto Frontier Ví dụ (SciFact dataset):

                Quality ↑
                    │
                    │      ● gpt-4.1-mini k=3 (best bang-for-buck)
                    │    ●
                    │  ●     ● gpt-4.1 k=5
                    │          ● gpt-4.1-mini k=10
                    │               ● gpt-5.2 k=3 (expensive & slower)
                    └──────────────────────── Cost →

Non-dominated pipelines nằm trên frontier.
Pipelines bên dưới frontier → tốn hơn HOẶC kém hơn → loại bỏ.
```

Ví dụ từ paper: `gpt-4.1-mini` với `k=3` chỉ tốn $0.0075/run nhưng đạt readiness 0.86 (SLA-first), trong khi `gpt-5.2` với `k=3` tốn $0.008/run nhưng readiness chỉ 0.833, và chậm hơn 2x.

### Privacy & Cost Data

> "For privacy and governance, traces record hashed ticket identifiers and can redact or exclude raw user content, with retention and access controlled at the artifact storage layer."
> — LLM Readiness Harness

Khi track cost, cần lưu ý:
- Hash sensitive identifiers (user IDs, ticket IDs)
- Redact PII từ traces trước khi store
- Control access to cost data (business-sensitive)
- Versioned manifests cho reproducibility

---

## 9. Thiết kế Observability cho Harness

### Architecture Pattern

```
┌─────────────────────────────────────────────────────────┐
│                    Agent Harness                         │
│                                                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐             │
│  │ Context  │  │   LLM    │  │  Tools   │             │
│  │  Engine  │  │  Client  │  │  Router  │             │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘             │
│       │              │              │                   │
│       ▼              ▼              ▼                   │
│  ┌──────────────────────────────────────────────┐       │
│  │         OpenTelemetry SDK                    │       │
│  │  ┌─────────┐ ┌──────────┐ ┌───────────┐     │       │
│  │  │ Tracer  │ │  Meter   │ │  Logger   │     │       │
│  │  └────┬────┘ └────┬─────┘ └─────┬─────┘     │       │
│  └───────┼───────────┼─────────────┼────────────┘       │
│          └───────────┼─────────────┘                    │
│                      ▼                                  │
│  ┌──────────────────────────────────────────────┐       │
│  │         OTLP Exporter                        │       │
│  └──────────────────┬───────────────────────────┘       │
└─────────────────────┼───────────────────────────────────┘
                      ▼
         ┌────────────────────────┐
         │   OTel Collector       │
         │  (batch, filter, route)│
         └──────┬─────┬──────┬───┘
                │     │      │
                ▼     ▼      ▼
         ┌──────┐ ┌──────┐ ┌──────┐
         │Jaeger│ │Prom. │ │ Loki │
         │Traces│ │Metric│ │ Logs │
         └──────┘ └──────┘ └──────┘
                      │
                      ▼
               ┌──────────┐
               │ Grafana  │
               │Dashboard │
               └──────────┘
```

### VeRO Pattern: Hooks + Tools

VeRO phân biệt giữa **tools** (explicit interfaces) và **hooks** (transparent instrumentation):

> "Tools provide explicit interfaces to agents; hooks ensure consistent behavior across different scaffolds."
> — VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480)

| Component | Type | Chức năng |
|-----------|------|-----------|
| **ExperimentViewer** | Tool | Agent chủ động query traces/scores |
| **ExperimentRunner** | Tool | Gated interface, enforce budget constraints |
| **Auto-commit hook** | Hook | Mỗi file change → Git commit (transparent) |
| **Budget hook** | Hook | Tự động decrement eval budget (transparent) |
| **Trace hook** | Hook | Tự động capture spans (transparent) |

**Key design:** Hooks đảm bảo **standardization bất kể agent scaffold khác nhau**. Dù optimizer dùng Claude Code tools hay OpenAI Agents SDK, hooks vẫn tạo consistent telemetry.

### Checklist thiết kế

```
□ Mọi LLM call đều có span với token count + latency
□ Mọi tool call đều có span với input/output + status
□ Mọi retrieval call đều có span với query + results count + latency
□ Mọi policy check đều có span với pass/fail + violation types
□ Cost estimation tự động từ token counts
□ Trace IDs correlate across logs, metrics, traces
□ Sensitive data hashed/redacted trước khi store
□ Retention policy cho mỗi layer (raw/structured/aggregate)
□ Alerts cho: cost spike, latency degradation, error rate increase
□ Dashboard cho: per-model comparison, per-session breakdown, trend over time
```

---

## 10. Anti-patterns

### ❌ Anti-pattern 1: Log mọi thứ, không cấu trúc

```
# SAI: Unstructured logging
print(f"Called model {model} with {len(prompt)} chars")
print(f"Got response: {response[:100]}")
logger.info(f"Tokens: {tokens}")

# ĐÚNG: Structured spans với standard attributes
with tracer.start_as_current_span("llm.generate") as span:
    span.set_attribute("gen_ai.system", "anthropic")
    span.set_attribute("gen_ai.request.model", model)
    span.set_attribute("gen_ai.usage.input_tokens", input_tokens)
    span.set_attribute("gen_ai.usage.output_tokens", output_tokens)
```

**Hậu quả:** Unstructured logs không queryable, không aggregate được, không connect được với traces.

### ❌ Anti-pattern 2: Chỉ log errors, bỏ qua happy path

```
# SAI: Chỉ log khi lỗi
try:
    response = llm.invoke(prompt)
except Exception as e:
    logger.error(f"LLM call failed: {e}")

# ĐÚNG: Log LUÔN — cả success lẫn failure
# Vì bạn cần: baseline latency, token trends, cost patterns
```

**Hậu quả:** Không có baseline → không biết khi nào degrade. Không có token tracking → cost surprise.

### ❌ Anti-pattern 3: Summarize quá sớm, mất raw data

> "Compressed feedback often removes the information needed to trace downstream failures to earlier harness decisions."
> — Meta-Harness

```
# SAI: Chỉ lưu aggregate
metrics = {"avg_latency": 2.5, "total_cost": 1.2, "success_rate": 0.95}

# ĐÚNG: Lưu raw traces + aggregate
# Raw → debug edge cases
# Aggregate → dashboards & alerts
```

**Hậu quả:** Khi có edge case bug, không có data để debug. Meta-Harness cho thấy agent optimize tốt hơn khi có access đến raw traces.

### ❌ Anti-pattern 4: Track latency nhưng không track PERCENTILES

```
# SAI: Chỉ average
avg_latency = sum(latencies) / len(latencies)  # 2.5s — looks fine!

# ĐÚNG: Track percentiles
# p50 = 1.8s, p95 = 8.2s, p99 = 15.3s
# → p95 cho thấy 5% users chờ 8+ giây!
```

**Hậu quả:** Average che giấu tail latency. Users phàn nàn nhưng dashboard nói "mọi thứ bình thường".

### ❌ Anti-pattern 5: Không redact sensitive data trong traces

```
# SAI: Store raw prompts với PII
span.set_attribute("prompt", f"Dear {user.name}, your SSN {user.ssn}...")

# ĐÚNG: Hash hoặc redact
span.set_attribute("prompt_hash", hash(prompt))
span.add_event("gen_ai.content.prompt", attributes={
    "gen_ai.prompt": redact_pii(prompt)
})
```

**Hậu quả:** GDPR/privacy violation. Traces trở thành attack surface.

---

## 11. Nguồn tham khảo

### Papers

| Source | Nội dung |
|---|---|
| LLM Readiness Harness [arxiv:2603.27355](https://arxiv.org/abs/2603.27355) | End-to-end readiness harness: OpenTelemetry spans, readiness scores, cost-utility frontiers, CI quality gates |
| VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480) | Evaluation harness: structured execution traces, versioned snapshots, budget-controlled evaluation, auto-commit hooks |
| Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052) | Raw execution traces qua filesystem > compressed summaries; 10M tokens diagnostic info per eval; proposer reads 82 files/iteration |

### Thực hành

| Source | Nội dung |
|---|---|
| [OpenTelemetry — GenAI Semantic Conventions](https://opentelemetry.io/blog/2024/llm-observability/) | Standard `gen_ai.*` namespace: model, tokens, system, finish_reasons; traces + metrics + logs integration |
| [OpenTelemetry — AI Agent Observability](https://opentelemetry.io/blog/2025/ai-agent-observability/) | Agent application + framework semantic conventions; baked-in vs external instrumentation; GenAI SIG roadmap |
| [OTel GenAI Monitor Guide](https://oneuptime.com/blog/post/2026-02-06-monitor-llm-opentelemetry-genai-semantic-conventions/view) | Practical Python instrumentation: spans, token histograms, custom metrics, content logging, alerts |
| [OpenAI — Harness Engineering](https://openai.com/index/harness-engineering/) | 1M LOC, 0 manual code; garbage collection agents; layered observability |
| [Louis Bouchard — The Missing Layer](https://www.louisbouchard.ai/harness-engineering/) | "More logs, traces, and replayability"; observability là không thể thiếu |
| [LangChain — Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) | Chỉ thay harness: ngoài Top 30 → Top 5; observability hooks là key lever |

---

## Tiếp theo

- **Phase 6.2: Evaluation & Metrics** → Readiness scores, scenario-based weighting, Pareto frontiers, regression detection
- **Phase 6.3: CI/CD Integration** → Quality gates, prompt version tracking, A/B testing, drift detection
- **Phase 7: Long-running** → Sprint-based execution, context resets, structural drift prevention

---

*Research compiled April 2026 từ: LLM Readiness Harness · VeRO (Scale AI) · Meta-Harness (Stanford) · OpenTelemetry GenAI SIG · OpenAI · Louis Bouchard · LangChain*
