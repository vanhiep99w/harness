# Context Window Management — Quản lý bộ nhớ làm việc của LLM

> **Phase 1.2** trong [Harness Components Roadmap](harness-components-roadmap.md)
> Thuộc layer: **Context Engineering** — quyết định "model nhìn thấy gì"
>
> Nguồn: Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723), LLM Readiness Harness [arxiv:2603.27355](https://arxiv.org/abs/2603.27355), Focus Agent [arxiv:2601.07190](https://arxiv.org/abs/2601.07190), Lost in the Middle [arxiv:2307.03172](https://arxiv.org/abs/2307.03172), Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477), GEMS [arxiv:2603.28088](https://arxiv.org/abs/2603.28088), LLMLingua-2 (Microsoft), KVzip (NeurIPS 2025), Acon [arxiv:2501.09547](https://arxiv.org/abs/2501.09547), TurboQuant (Google, ICLR 2026), Anthropic, Karpathy

---

## Mục lục

1. [Context Window là gì?](#1-context-window-là-gì)
2. [Giới hạn context window của từng model](#2-giới-hạn-context-window-của-từng-model)
3. [Context Rot — Tại sao context dài lại giảm hiệu quả](#3-context-rot--tại-sao-context-dài-lại-giảm-hiệu-quả)
4. [Lost in the Middle — Hiện tượng "mất giữa chừng"](#4-lost-in-the-middle--hiện-tượng-mất-giữa-chừng)
5. [Context Anxiety — Model vội kết thúc khi gần limit](#5-context-anxiety--model-vội-kết-thúc-khi-gần-limit)
6. [Compaction — Nén context để giữ gọn](#6-compaction--nén-context-để-giữ-gọn)
7. [Context Resets — Xóa sạch, bắt đầu lại](#7-context-resets--xóa-sạch-bắt-đầu-lại)
8. [Compaction vs Context Resets — Khi nào dùng cái nào?](#8-compaction-vs-context-resets--khi-nào-dùng-cái-nào)
9. [Advanced: Các kỹ thuật nén context từ research](#9-advanced-các-kỹ-thuật-nén-context-từ-research)
10. [Thực hành: Thiết kế context strategy cho agent](#10-thực-hành-thiết-kế-context-strategy-cho-agent)
11. [Papers và nguồn tham khảo](#11-papers-và-nguồn-tham-khảo)

---

## 1. Context Window là gì?

### Định nghĩa

Context window là **bộ nhớ làm việc (working memory)** của LLM — tổng số tokens mà model có thể "nhìn thấy" tại một thời điểm. Nó chứa mọi thứ: system prompt, conversation history, tool definitions, retrieved documents, và user messages.

> **"LLM = CPU. Context window = RAM. Bạn = hệ điều hành quyết định load gì vào RAM."**
> — Andrej Karpathy

### Phép ẩn dụ: Bàn làm việc

```
Context window = bàn làm việc có kích thước cố định

┌─────────────────────────────────────────────┐
│  📄 System prompt                            │
│  📄 AGENTS.md                                │
│  📄 Tool definitions (10 tools × ~200 tok)  │
│  📄 Retrieved docs (RAG)                     │
│  📄 Conversation history                     │
│  📄 Current user message                     │
│  📄 Model's reasoning & response             │
│                                              │
│  ⚠️ Khi bàn đầy → phải bỏ bớt hoặc gấp lại│
└─────────────────────────────────────────────┘
```

### Input tokens vs Output tokens

```
Context window = Input tokens + Output tokens

Input tokens:
  system prompt + history + tools + user message + retrieved docs

Output tokens:
  model's response (reasoning + code + text)

Tổng cả hai KHÔNG được vượt context window limit
```

---

## 2. Giới hạn context window của từng model

### Bảng so sánh (Tháng 3/2026)

| Model | Context Window | Output Tokens Max | Ghi chú |
|-------|:-:|:-:|--------|
| **Gemini 3.1 Pro** | 2M tokens | ~65K | Context lớn nhất, multimodal |
| **Gemini 2.5 Pro** | 1M tokens | ~65K | Stable, production-ready |
| **Claude Opus 4.6** | 1M tokens | ~32K | Mạnh coding, long-context coherence |
| **Claude Sonnet 4.5** | 200K tokens | ~16K | Nhanh, cost-effective |
| **GPT-5.4** | 1M tokens (API) | ~32K | 272K standard, 1M qua API |
| **GPT-4.1** | 128K tokens | ~16K | Legacy, vẫn phổ biến |

### Maximum Context Window (MCW) vs Maximum Effective Context Window (MECW)

Đây là khái niệm **quan trọng nhất** cần hiểu:

```
MCW  = context window quảng cáo (ví dụ: 1M tokens)
MECW = context window thực tế hiệu quả (thường nhỏ hơn nhiều)

┌──────────────────────────────────────────────┐
│                                               │
│  100%  ██████████  Performance                │
│   90%  ██████████                             │
│   80%  ██████████████                         │
│   70%  ██████████████████                     │
│   60%  ██████████████████████                 │
│   50%  ██████████████████████████             │
│        ─────────┬──────────┬──────            │
│              MECW       MCW                   │
│         (hiệu quả)  (tối đa)                 │
│                                               │
│  Performance giảm DẦN, không giảm đột ngột   │
└──────────────────────────────────────────────┘
```

> **Key insight:** Model có context 1M tokens không có nghĩa nó "hiểu" 1M tokens cùng lúc. Performance giảm dần khi context tăng — đặc biệt đối với tasks cần reasoning sâu (không phải simple retrieval).

### Token là gì? Quy đổi nhanh

```
1 token ≈ 4 ký tự tiếng Anh
1 token ≈ 0.75 từ tiếng Anh
1 dòng code ≈ 10–20 tokens
1 trang A4 ≈ 500 tokens
1 file 300 dòng ≈ 4,000–6,000 tokens

→ 128K tokens ≈ 96,000 từ ≈ 250 trang A4
→ 1M tokens ≈ 750,000 từ ≈ 1,500 trang A4
```

---

## 3. Context Rot — Tại sao context dài lại giảm hiệu quả

### Định nghĩa

> **Context rot** = sự suy giảm dần chất lượng output khi context ngày càng dài, **trước khi** chạm giới hạn token tối đa.
> — Term được Chroma Research định nghĩa và nghiên cứu: *"Context rot: How increasing input tokens impacts LLM performance"* (2025); được NLAHs paper [arxiv:2603.25723](https://arxiv.org/abs/2603.25723) cite như một trong các bottleneck chính của long-horizon agents.

Hiện tượng này KHÔNG phải do hết chỗ — mà do **attention bị phân tán**.

### Cơ chế kỹ thuật

```
1. ATTENTION DILUTION (Pha loãng attention)
   ┌─────────────────────────────────────────┐
   │  Context ngắn (5K tokens):              │
   │  Mỗi token nhận weight attention cao    │
   │  → Model "tập trung" tốt               │
   │                                         │
   │  Context dài (500K tokens):             │
   │  Attention phải chia cho 500K tokens    │
   │  → Signal-to-noise ratio cực thấp      │
   │  → Model bỏ sót thông tin quan trọng   │
   └─────────────────────────────────────────┘

2. NOISE ACCUMULATION (Tích lũy nhiễu)
   ┌─────────────────────────────────────────┐
   │  Session dài → tích lũy:               │
   │  • Failed attempts                      │
   │  • Error logs                           │
   │  • Debugging traces                     │
   │  • Repeated instructions                │
   │                                         │
   │  Noise tích lũy > Signal hữu ích       │
   │  → "Rác" overwhelm "vàng"              │
   └─────────────────────────────────────────┘

3. CONTEXT POISONING (Đầu độc context)
   ┌─────────────────────────────────────────┐
   │  Agent ghi nhận kết quả sai → lần sau  │
   │  agent đọc lại → tin kết quả sai       │
   │  → Reinforcement loop of errors         │
   │                                         │
   │  Agent hallucinate bước 3               │
   │  → Bước 5 tham chiếu bước 3 sai        │
   │  → Bước 8 build trên bước 5 sai        │
   │  → Toàn bộ session bị "nhiễm"          │
   └─────────────────────────────────────────┘
```

### Bằng chứng từ papers

| Source | Phát hiện |
|--------|-----------|
| **llvm-autofix** [arxiv:2603.20075](https://arxiv.org/abs/2603.20075) | Frontier models giảm **60%** hiệu suất khi chuyển từ general software bugs sang **compiler bugs** (domain gap). GPT-4o thất bại vì "CtxtLimit" — tool output dài vượt 64K context window, xác nhận context rot trong large codebases |
| **Meta-Harness** [arxiv:2603.28052](https://arxiv.org/abs/2603.28052) | Harness tối ưu dùng ít hơn **4x context tokens** nhưng tăng +7.7 điểm accuracy — ít tokens = tốt hơn |
| **LLM Readiness** [arxiv:2603.27355](https://arxiv.org/abs/2603.27355) | gpt-5.2 có latency ~9s do context processing nặng; model lớn hơn ≠ tốt hơn |
| **NLAHs** [arxiv:2603.25723](https://arxiv.org/abs/2603.25723) | Full-featured harness (TRAE) dùng **16.3M vs 1.2M tokens** (~13.6x) so với không có harness skill — cách orchestrate context quan trọng hơn kích thước context window |
| **Focus Agent** [arxiv:2601.07190](https://arxiv.org/abs/2601.07190) | Agent tự prune context giảm **22.7%** tokens mà vẫn giữ accuracy |

### Dấu hiệu nhận biết context rot

```
Khi agent bắt đầu:
  ❌ Lặp lại code đã xóa
  ❌ Quên instructions đã nhận ở đầu session
  ❌ Tạo code mâu thuẫn với code trước đó
  ❌ Hallucinate API/function names
  ❌ Response chất lượng giảm rõ rệt
  ❌ Bỏ qua constraints trong system prompt

→ Đó là context rot. Cần compaction hoặc reset.
```

---

## 4. Lost in the Middle — Hiện tượng "mất giữa chừng"

### Paper gốc

> **"Lost in the Middle: How Language Models Use Long Contexts"**
> Nelson F. Liu, Kevin Lin, John Hewitt et al. (Stanford)
> [arxiv:2307.03172](https://arxiv.org/abs/2307.03172) | TACL 2024

### Hiện tượng

LLM chú ý nhiều nhất vào thông tin ở **đầu** và **cuối** context window, bỏ qua thông tin ở **giữa**. Tạo thành **đường cong hình chữ U (U-shaped curve)**:

```
Retrieval Accuracy
  ▲
  │
100%│  ██                                        ██
 90%│  ████                                    ████
 80%│  ██████                                ██████
 70%│  ████████                            ████████
 60%│  ██████████                        ██████████
 50%│  ████████████                    ████████████
 40%│  ██████████████████████████████████████████████
  │
  └──────────────────────────────────────────────────►
     Position 1     Position 10    Position 20
     (đầu)          (giữa)         (cuối)

     ▲                 ▲                ▲
     │                 │                │
  Primacy           "Lost in          Recency
  bias              the middle"       bias
```

### Tại sao xảy ra?

3 nguyên nhân chính từ kiến trúc Transformer:

| Nguyên nhân | Mô tả |
|-------------|--------|
| **Positional encoding bias** | RoPE (Rotary Position Embeddings) gán weight cao hơn cho tokens gần nhau — tokens ở giữa xa cả đầu lẫn cuối |
| **Causal masking** | Trong autoregressive models, mỗi token chỉ "nhìn" tokens trước nó — tokens ở cuối có nhiều thông tin hơn |
| **Training data bias** | Data training thường có thông tin quan trọng ở đầu/cuối (tiêu đề, kết luận) |

### Ảnh hưởng thực tế

```
RAG pipeline trả 20 documents:
  Doc 1-3:   Model đọc kỹ ✅
  Doc 4-17:  Model skip hoặc đọc lướt ❌  ← Lost!
  Doc 18-20: Model đọc kỹ ✅

→ Nếu answer nằm trong doc 10?
→ Model có thể miss hoàn toàn!
```

### Chiến lược giảm thiểu

| Strategy | Mô tả | Khi nào dùng |
|----------|--------|-------------|
| **Strategic ordering** | Đặt docs quan trọng nhất ở đầu/cuối | Luôn luôn |
| **Reranking** | Cross-encoder sắp lại thứ tự relevance | RAG systems |
| **Fewer, better chunks** | Ít docs nhưng chất lượng cao | High-precision tasks |
| **Multi-pass extraction** | Nhiều lần inference thay vì 1 lần | Mission-critical |
| **Chunking strategy** | Chunks nhỏ hơn, overlap | Document QA |

---

## 5. Context Anxiety — Model vội kết thúc khi gần limit

### Định nghĩa

> **Context anxiety** = hiện tượng model bắt đầu **vội vàng, tắt góc, hoặc tuyên bố "xong"** khi "cảm nhận" context window sắp đầy — dù vẫn còn chỗ.

### Cơ chế

Model được train trên data có pattern: khi conversation dài → thường kết thúc. Model "học" được pattern này và áp dụng quá mức:

```
Context usage:
  0%────────50%────────80%────────100%
                        │
                        ▼
              Model bắt đầu:
              • Rush to finish
              • Tuyên bố "done" sớm
              • Summarize thay vì implement
              • Skip steps trong process
              • Giảm chất lượng code
```

### Biểu hiện thực tế (từ Anthropic)

> Anthropic phát hiện 2 failure modes chính khi Claude chạy long-running tasks:
>
> **Failure 1: "One-shotting"** — Agent cố làm mọi thứ trong 1 session, chạy hết context giữa chừng, để lại code nửa vời cho session sau.
>
> **Failure 2: "Early completion"** — Sau vài session, agent nhìn quanh thấy có progress → tuyên bố job done, dù nhiều features chưa hoàn thành.
>
> — [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)

### Cách phát hiện

```
⚠️ Agent đang bị context anxiety nếu:
  • Summarize thay vì thực hiện action
  • Nói "I've completed the task" nhưng chưa test
  • Skip validation steps
  • Code quality giảm đột ngột
  • Response ngắn hơn bình thường
  • Bỏ qua edge cases mà trước đó đã xử lý
```

### Giải pháp

| Giải pháp | Mô tả |
|-----------|--------|
| **Context resets** | Xóa sạch context, bắt đầu session mới với handoff artifact |
| **Sprint contracts** | Agree "done criteria" trước khi bắt đầu — agent không tự quyết done |
| **Feature checklist** | File `features.json` với field `passes: false` — agent chỉ mark done khi pass |
| **Incremental work** | Prompt agent làm 1 feature tại 1 thời điểm, không try to do everything |
| **Explicit testing** | Bắt agent test end-to-end trước khi mark done |

### Sự tiến hóa của models

```
Claude Sonnet 4.5  → Context anxiety mạnh ở ~80% capacity
                     → Context resets là ESSENTIAL

Claude Opus 4.6    → Context anxiety giảm đáng kể
                     → 1M tokens, maintain coherence lâu hơn
                     → Context resets vẫn tốt nhưng ít bắt buộc

GPT-5.4            → Cải thiện so với GPT-4.1
                     → Vẫn cần harness patterns cho long tasks
```

> **Lưu ý:** Model càng mới → context anxiety càng giảm,  nhưng KHÔNG mất hoàn toàn. Harness patterns (compaction, resets) vẫn quan trọng cho production.

---

## 6. Compaction — Nén context để giữ gọn

### Định nghĩa

> **Compaction** = kỹ thuật nén (summarize) conversation history cũ thành dạng ngắn gọn, giữ thông tin quan trọng, loại bỏ noise — nhằm kéo dài thời gian làm việc trong 1 context window.

### Cơ chế hoạt động

```
TRƯỚC compaction:
┌─────────────────────────────────────────────┐
│  System prompt (500 tokens)                  │
│  Turn 1: User + Assistant (2000 tokens)     │
│  Turn 2: User + Assistant (3000 tokens)     │
│  Turn 3: User + Assistant (1500 tokens)     │  ← Noise: debug logs
│  Turn 4: User + Assistant (2500 tokens)     │  ← Noise: failed attempt
│  Turn 5: User + Assistant (1000 tokens)     │
│  ... (total: 80,000 tokens)                 │
│  [APPROACHING LIMIT]                         │
└─────────────────────────────────────────────┘

SAU compaction:
┌─────────────────────────────────────────────┐
│  System prompt (500 tokens)                  │
│  [SUMMARY] Previous work: (1500 tokens)     │  ← Tóm tắt tất cả
│    • Created auth module with JWT            │
│    • Fixed DB connection pool issue          │
│    • API routes: /users, /posts completed    │
│    • Current: working on /comments           │
│  Turn 5: User + Assistant (1000 tokens)     │  ← Recent, giữ nguyên
│  [ROOM FOR 90,000+ MORE TOKENS]             │
└─────────────────────────────────────────────┘
```

### Ưu điểm và nhược điểm

| | Compaction |
|---|---|
| ✅ **Ưu** | Tiếp tục work mà không mất context hoàn toàn |
| ✅ **Ưu** | Giảm token cost (ít tokens = rẻ hơn) |
| ✅ **Ưu** | Tự động, không cần human intervention |
| ❌ **Nhược** | Summary có thể miss chi tiết quan trọng |
| ❌ **Nhược** | Tích lũy "summarization errors" qua nhiều lần compact |
| ❌ **Nhược** | Context poisoning — nếu summary chứa info sai, mọi thứ sau đó sai theo |

### Anthropic's experience

> "Compaction isn't sufficient. Even with compaction, Opus 4.5 running in a loop across multiple context windows will fall short of building a production-quality web app. Claude's failures manifested in two patterns: trying to do too much at once (running out of context mid-implementation), and declaring the job done too early."
> — [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)

### Các loại compaction

| Loại | Mô tả | Token savings | Risk |
|------|--------|:--:|:--:|
| **FIFO (First-In-First-Out)** | Xóa messages cũ nhất | ⭐⭐⭐ | ⭐⭐⭐ (mất context cũ) |
| **Sliding window** | Giữ N messages gần nhất, xóa phần trước | ⭐⭐⭐ | ⭐⭐ |
| **Summarization** | LLM tóm tắt history cũ thành paragraph | ⭐⭐⭐⭐ | ⭐⭐ (summary sai) |
| **Living summary** | Summary được cập nhật liên tục (không tạo mới) | ⭐⭐⭐⭐⭐ | ⭐ (tốt nhất) |
| **Self-summarization (RL-trained)** | Model tự summary trong RL training → strategy tối ưu hóa cùng model | ⭐⭐⭐⭐⭐ | ⭐ (Composer 2) |
| **Semantic pruning** | Score importance, giữ tokens quan trọng | ⭐⭐⭐⭐ | ⭐ |
| **Hierarchical compression** | Raw facts giữ nguyên, reasoning traces nén thành "Experiences" | ⭐⭐⭐⭐⭐ | ⭐ (GEMS) |
| **Agent-controlled** | Agent tự quyết khi nào compact và compact gì | ⭐⭐⭐⭐⭐ | ⭐ (Focus Agent) |

### Focus Agent — Agent tự quản lý memory (SOTA)

> **"Active Context Compression: Autonomous Memory Management in LLM Agents"**
> [arxiv:2601.07190](https://arxiv.org/abs/2601.07190) | Jan 2026

Focus Agent cho phép agent **tự quyết** khi nào cần nén context:

```
Agent workflow:
  1. START_FOCUS("Debug database connection")
     → Tạo checkpoint trong history
  
  2. EXPLORE
     → Agent đọc files, chạy tests, debug
     → Tích lũy raw interaction history
  
  3. COMPLETE_FOCUS
     → Agent tự tóm tắt: findings, bugs, solutions
     → Structured summary lưu vào "Knowledge block"
  
  4. WITHDRAW (Pruning)
     → Raw history bị XÓA khỏi active context
     → Chỉ giữ Knowledge block (compact)
     → Context size giảm đáng kể

Kết quả:
  • Token giảm 22.7% (14.9M → 11.5M tokens)
  • Accuracy giữ nguyên (~60% trên SWE-bench Lite)
  • Agent tự manage memory, không cần human intervention
```

### Composer 2 — Self-Summarization trong RL (2026)

> **Composer 2 Technical Report** (Cursor)
> [arxiv:2603.24477](https://arxiv.org/abs/2603.24477) | Mar 2026

Composer 2 đưa compaction lên **level mới**: model tự summary **trong quá trình RL training**, cả model lẫn summary strategy được optimize đồng thời:

```
Traditional compaction:       Composer 2:
  Prompt nói cách summary     Model TỰ HỌC cách summary
  → Static, hand-designed     → Optimized qua RL signal
  → Tách biệt khỏi model     → Integrated vào model weights
  → KV cache bị invalidate    → KV cache REUSE được

Kết quả:
  • Self-summary > prompt-based compaction
  • Ít tokens hơn, reuse KV cache
  • Summary strategy co-evolve với model capability
```

> **Key insight:** Compaction không cần phải do harness quyết định — model có thể **tự học** khi nào và cách nào nên summary qua RL training.

### GEMS — Hierarchical Memory Compression (2026)

> **GEMS: Agent-Native Multimodal Generation**
> [arxiv:2603.28088](https://arxiv.org/abs/2603.28088) | Mar 2026

GEMS paper bổ sung thêm evidence cho hierarchical compression:

```
GEMS Memory Architecture:
  ┌── Factual States (giữ raw) ──────────────────┐
  │  • Generated images                           │
  │  • User prompts                                │
  │  • Verification feedback                       │
  │  → Cần giữ nguyên để so sánh, reference       │
  └──────────────────────────────────────────────┘
  ┌── Experiential Summaries (nén) ──────────────┐
  │  • Raw reasoning traces → compressed into    │
  │    structured "Experiences"                   │
  │  • Chỉ giữ: quyết định, kết quả, patterns   │
  │  → Nén > giữ full traces (ablation, Fig.4)  │
  └──────────────────────────────────────────────┘

Key finding: More information ≠ better.
Compressed experiences > raw reasoning traces.
```

---

## 7. Context Resets — Xóa sạch, bắt đầu lại

### Định nghĩa

> **Context reset** = kết thúc session hiện tại hoàn toàn, bắt đầu session mới với context **sạch hoàn toàn** — chỉ truyền state thông qua **handoff artifacts** (files trên disk).

### So sánh hình ảnh

```
COMPACTION = Dọn bàn, giữ notes quan trọng
  ┌──────────┐     ┌──────────┐
  │ 📄📄📄📄 │ ──► │ 📋📄     │
  │ 📄📄📄📄 │     │          │  Summary + recent
  │ 📄📄📄📄 │     │          │
  └──────────┘     └──────────┘

CONTEXT RESET = Đổi ca, giao sổ cho người tiếp theo
  ┌──────────┐     ┌──────────┐
  │ 📄📄📄📄 │     │ 📋       │
  │ 📄📄📄📄 │ ──► │          │  Chỉ có handoff artifact
  │ 📄📄📄📄 │     │          │  Context 100% fresh
  └──────────┘     └──────────┘
      Agent A          Agent B
      (kết thúc)       (bắt đầu mới)
```

### Anthropic's two-fold solution

Anthropic thiết kế kiến trúc **2 agents** cho long-running tasks:

```
┌─── SESSION 1: INITIALIZER AGENT ───────────────────┐
│                                                      │
│  Prompt: "Set up the environment"                    │
│                                                      │
│  Actions:                                            │
│  1. Tạo init.sh (setup script)                      │
│  2. Tạo claude-progress.txt (progress log)          │
│  3. Tạo feature_list.json (200+ features, passes:false) │
│  4. Git commit initial state                         │
│  5. Viết README                                      │
│                                                      │
│  Output: Structured environment trên disk            │
└──────────────────────────────────────────────────────┘
         │
         ▼  (context reset — Agent mới, context sạch)
┌─── SESSION 2..N: CODING AGENT ─────────────────────┐
│                                                      │
│  Bước 1: Orientation (mỗi session)                  │
│    $ pwd                                             │
│    $ cat claude-progress.txt                         │
│    $ cat feature_list.json | grep "passes.*false"   │
│    $ git log --oneline -20                          │
│                                                      │
│  Bước 2: Verify existing functionality               │
│    $ bash init.sh                                    │
│    → Start dev server, run smoke test               │
│    → Nếu broken → fix trước khi tiếp tục           │
│                                                      │
│  Bước 3: Implement 1 feature                        │
│    → Code → Test end-to-end → Mark passes: true     │
│                                                      │
│  Bước 4: Clean exit                                 │
│    $ git commit -m "feat: add [feature name]"       │
│    → Update claude-progress.txt                     │
│    → Code must be in mergeable state                │
│                                                      │
└──────────────────────────────────────────────────────┘
         │
         ▼  (context reset)
┌─── SESSION 3..N: CODING AGENT (repeat) ────────────┐
│  (Same pattern: orient → verify → implement → exit) │
└──────────────────────────────────────────────────────┘
```

### Handoff artifacts — Cầu nối giữa sessions

| Artifact | Nội dung | Format |
|----------|----------|--------|
| `claude-progress.txt` | Log tất cả progress, quyết định, issues | Plain text |
| `feature_list.json` | Danh sách features + status passes/fails | JSON |
| `init.sh` | Script setup environment | Bash |
| Git history | `git log`, `git diff` | Git |
| `README.md` | Architecture overview | Markdown |

> **Key insight từ Anthropic:** Agent mới bắt đầu session bằng cách đọc `progress.txt` + `git log` — giống **nhân viên mới đọc handoff notes** từ ca trước. JSON format cho feature list vì model ít likely modify JSON sai so với Markdown.

> **Research backing (NLAHs):** Concept "file-backed state" được NLAHs paper [arxiv:2603.25723](https://arxiv.org/abs/2603.25723) formalize với 3 properties: **externalized** (state ghi ra file, không giữ trong transient context), **path-addressable** (stages sau reopen bằng đúng path), **compaction-stable** (state survive truncation, restart, delegation). Đây là research validation cho pattern context resets với handoff artifacts.

### Ưu điểm và nhược điểm

| | Context Reset |
|---|---|
| ✅ **Ưu** | Context 100% sạch — không context rot, không noise |
| ✅ **Ưu** | Không context anxiety (session mới = fresh start) |
| ✅ **Ưu** | Mỗi session focused, incremental |
| ✅ **Ưu** | Git history = undo/rollback miễn phí |
| ❌ **Nhược** | Agent phải "learn" context từ đầu mỗi session |
| ❌ **Nhược** | Overhead: orientation phase tốn tokens |
| ❌ **Nhược** | Handoff artifacts phải đủ tốt, nếu không agent bị "lost" |
| ❌ **Nhược** | Phức tạp hơn compaction (cần thiết kế artifact format) |

---

## 8. Compaction vs Context Resets — Khi nào dùng cái nào?

### Decision framework

```
                    Bạn cần gì?
                        │
            ┌───────────┴───────────┐
            ▼                       ▼
    Task ngắn/trung bình      Task dài/phức tạp
    (< 30 phút)               (> 1 giờ, multi-feature)
            │                       │
            ▼                       ▼
      COMPACTION               CONTEXT RESETS
    (nén history,              (sessions riêng biệt,
     tiếp tục)                  handoff artifacts)
```

### So sánh chi tiết

| Dimension | Compaction | Context Reset |
|-----------|:---------:|:-----------:|
| **Best for** | Short–medium tasks | Long-running, multi-feature |
| **Context quality** | Giảm dần theo thời gian | Luôn fresh |
| **Setup complexity** | Thấp (built-in) | Cao (cần thiết kế artifacts) |
| **Token efficiency** | Trung bình | Cao (chỉ dùng tokens cần thiết) |
| **Risk of context rot** | Cao (tích lũy) | Thấp (reset mỗi session) |
| **Risk of context anxiety** | Cao (context vẫn lớn) | Thấp (session ngắn) |
| **Information loss** | Summary có thể miss things | Handoff artifacts explicit |
| **Human intervention** | Không cần | Không cần (nếu automated) |
| **Rollback** | Khó (history đã nén) | Dễ (git revert) |

### Hybrid approach (Khuyến nghị)

Trong thực tế, cách tốt nhất là **kết hợp cả hai**:

```
┌─── Overall strategy: CONTEXT RESETS ─────────────┐
│                                                    │
│  Session 1 (Initializer)                          │
│  Session 2 (Coding) ──► compaction trong session  │
│  ──── Context Reset ────                          │
│  Session 3 (Coding) ──► compaction trong session  │
│  ──── Context Reset ────                          │
│  Session 4 (Coding) ──► compaction trong session  │
│                                                    │
│  Mỗi session: dùng COMPACTION để kéo dài         │
│  Giữa sessions: dùng RESET để clean up           │
└──────────────────────────────────────────────────┘
```

### Quy tắc chọn

| Tình huống | Dùng | Lý do |
|-----------|:-:|--------|
| Fix 1 bug simple | Compaction | Short task, no need for reset overhead |
| Implement 1 feature trong existing project | Compaction | Medium task, context vừa đủ |
| Build full app từ đầu | Reset | Multi-hour, multi-feature, cần incremental |
| Agent chạy > 30 phút liên tục | Reset | Context rot risk cao |
| Agent bắt đầu hallucinate/repeat | Reset | Context đã bị "nhiễm" |
| Agent bỏ qua instructions | Compact trước, nếu vẫn lỗi → Reset | Thử giải pháp nhẹ trước |

---

## 9. Advanced: Các kỹ thuật nén context từ research

### 9.1 Prompt Compression — LLMLingua-2 (Microsoft)

Nén **prompt text** trước khi gửi vào model, giảm tokens nhưng giữ semantics:

```
Original prompt (100 tokens):
"The user's application is built using React 18 with TypeScript.
 The backend uses FastAPI with PostgreSQL. They are experiencing
 an issue where the login endpoint returns a 500 error when..."

Compressed (40 tokens):
"App: React 18 + TypeScript, FastAPI + PostgreSQL.
 Issue: login endpoint 500 error when..."

→ 60% fewer tokens, same semantic meaning
```

**LLMLingua-2** dùng BERT-level encoder (distill từ GPT-4) để classify token importance — **3–6x nhanh** hơn LLMLingua v1.

### 9.2 KV Cache Compression — Inference-level optimization

KV cache là bottleneck chính cho long-context inference:

| Technique | Compression | Quality Loss | Venue |
|-----------|:-:|:-:|--------|
| **TurboQuant** (Google) | 6x memory reduce | ~Zero | [ICLR 2026](https://openreview.net/) |
| **KVzip** | 3–4x cache reduce | Negligible | [arxiv:2505.15751](https://arxiv.org/abs/2505.15751) |
| **PyramidKV** | Adaptive per layer | Low | [arxiv:2406.02069](https://arxiv.org/abs/2406.02069) |
| **ChunkKV** | Semantic chunk selection | Low | [arxiv:2411.17685](https://arxiv.org/abs/2411.17685) |
| **R-KV** | Reasoning-specific | Low | [arxiv:2501.12845](https://arxiv.org/abs/2501.12845) |

### 9.3 Agent Context Optimization — Acon

> **Acon: Agent Context Optimization**
> [arxiv:2501.09547](https://arxiv.org/abs/2501.09547) | Jan 2025
> Gradient-free framework nén cả observations lẫn interaction histories.

```
Acon workflow:
  1. Thu thập successful trajectory (đầy đủ context)
  2. Thu thập failed trajectory (context đã nén)
  3. LLM phân tích: "Tại sao compressed version fail?"
  4. Cập nhật compression guidelines
  5. Distill → smaller compressor model (giữ 95% quality)

Kết quả: giảm 26–54% peak tokens, cải thiện performance lên đến 46%
```

### 9.4 Hierarchical Memory Architecture (2026 Pattern)

Pattern production phổ biến nhất:

```
┌─────────────────────────────────────────────┐
│  Layer 1: WORKING MEMORY (in context)       │
│  • Recent 3-5 turns (raw)                   │
│  • Current task state                        │
│  • Active tool results                       │
│  Lifetime: current session                   │
├─────────────────────────────────────────────┤
│  Layer 2: EPISODIC MEMORY (summaries)       │
│  • Living summary of past interactions      │
│  • Key decisions and outcomes                │
│  • Structured progress log                   │
│  Lifetime: cross-session (via files)         │
├─────────────────────────────────────────────┤
│  Layer 3: LONG-TERM MEMORY (retrieval)      │
│  • Vector DB / knowledge graph              │
│  • Project documentation                     │
│  • Historical patterns and solutions         │
│  Lifetime: persistent (RAG)                  │
└─────────────────────────────────────────────┘
```

---

## 10. Thực hành: Thiết kế context strategy cho agent

### 10.1 Checklist thiết kế

- [ ] **Xác định task duration**: short (< 15 min), medium (15-60 min), long (> 1 hr)
- [ ] **Chọn primary strategy**: Compaction (short/medium) hoặc Reset (long)
- [ ] **Design handoff artifacts** (nếu dùng resets): progress file, feature list, init script
- [ ] **Implement compaction trigger**: khi nào compact? (% capacity, turn count, token count)
- [ ] **Handle Lost-in-Middle**: đặt critical info ở đầu/cuối prompt
- [ ] **Monitor context anxiety**: implement tests để detect early completion
- [ ] **Test degradation**: chạy long sessions, đo quality over time

### 10.2 Template: Context Strategy cho Coding Agent

```markdown
## Context Strategy

### Short tasks (< 15 min)
- No compaction needed
- Standard system prompt + AGENTS.md
- Direct implementation

### Medium tasks (15-60 min)
- Enable compaction at 70% capacity
- Compaction preserves: current task, recent 5 turns, key decisions
- Compaction discards: debug logs, failed attempts, redundant discussions

### Long tasks (> 1 hr)
- Use context resets between sprints
- Each sprint = 1 feature/subtask
- Handoff artifacts:
  - claude-progress.txt (living log)
  - feature_list.json (status tracking)
  - init.sh (environment setup)
  - Git commits with descriptive messages

### Orientation protocol (mỗi session mới)
1. pwd
2. cat claude-progress.txt
3. git log --oneline -20
4. cat feature_list.json | filter incomplete
5. bash init.sh (verify environment)
6. Smoke test existing features
7. Pick next incomplete feature
8. Implement → Test → Commit → Update progress
```

### 10.3 Anti-patterns

| Anti-pattern | Hậu quả | Fix |
|-------------|---------|-----|
| **Infinite context** | Nhồi mọi thứ vào context, không compact | Set compaction trigger ở 60-70% capacity |
| **Summary-only handoff** | Reset nhưng handoff chỉ có 1 paragraph summary | Structured artifacts: progress + features + git |
| **No verification** | Session mới bắt đầu code ngay, không verify existing | Always: orient → verify → implement |
| **Markdown features** | Feature list dạng Markdown (dễ bị model sửa) | Dùng JSON — model ít likely modify sai |
| **No git** | Không commit giữa sessions | Mỗi feature = 1 commit → rollback possible |
| **Ignoring rot signals** | Tiếp tục session khi agent đã hallucinate | Monitor signals → trigger reset |

---

## 11. Papers và nguồn tham khảo

### Core Papers cho Phase 1.2

| Paper | Relevance | Link |
|-------|-----------|------|
| **Lost in the Middle** (Stanford, 2024) | Hiện tượng U-shaped attention, foundational paper | [arxiv:2307.03172](https://arxiv.org/abs/2307.03172) |
| **Focus Agent** (Jan 2026) | Agent tự manage memory, autonomous compaction | [arxiv:2601.07190](https://arxiv.org/abs/2601.07190) |
| **Acon** (Jan 2025) | Gradient-free context optimization framework | [arxiv:2501.09547](https://arxiv.org/abs/2501.09547) |
| **LLMLingua-2** (Microsoft, 2024) | Prompt compression via distillation | [llmlingua.com](https://llmlingua.com/) |
| **KVzip** (NeurIPS 2025) | Query-agnostic KV cache compression | [arxiv:2505.15751](https://arxiv.org/abs/2505.15751) |
| **TurboQuant** (Google, ICLR 2026) | 3-bit KV cache, zero-loss, 6x memory reduce | [openreview.net](https://openreview.net/) |
| **R-KV** (NeurIPS 2025) | Reasoning-specific cache compression | [arxiv:2501.12845](https://arxiv.org/abs/2501.12845) |
| **ChunkKV** (NeurIPS 2025) | Semantic chunk selection cho KV cache | [arxiv:2411.17685](https://arxiv.org/abs/2411.17685) |

### Harness Papers liên quan (đã có trong repo)

| Paper | Relevance cho Context Management |
|-------|--------------------------------|
| [Meta-Harness](https://arxiv.org/abs/2603.28052) (Stanford) | 4x ít tokens = tốt hơn; harness tối ưu context usage |
| [NLAHs](https://arxiv.org/abs/2603.25723) (Tsinghua) | Token usage thay đổi 10-15x tùy harness; state semantics |
| [LLM Readiness](https://arxiv.org/abs/2603.27355) | Retrieval depth k là nút thắt; context quality > quantity |
| [llvm-autofix](https://arxiv.org/abs/2603.20075) | Context rot trong codebases lớn; -60% performance |
| [VeRO](https://arxiv.org/abs/2602.22480) | Versioned agent snapshots + budget-controlled evaluation → reproducible context isolation |
| [Composer 2](https://arxiv.org/abs/2603.24477) (Cursor) | Self-summarization trong RL > prompt-based compaction |
| [GEMS](https://arxiv.org/abs/2603.28088) | Hierarchical compression: compressed experiences > raw traces (ablation study Fig.4) |
| [DIG to Heal](https://arxiv.org/abs/2603.00309) | Observable multi-agent collaboration → context isolation per agent |

### Industry Sources

- [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) — Two-fold solution, handoff artifacts
- [Anthropic: Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps) — Context resets > compaction
- [Anthropic: Claude 4 prompting guide](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices) — Multi-context window workflows
- [Karpathy](https://x.com/karpathy) — "LLM = CPU, context = RAM"
- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/) — Knowledge base cập nhật liên tục

---

> **Tiếp theo:** Phase 1.3 — [Progressive Disclosure](harness-components-roadmap.md) — Instruction budget problem, short map + deeper sources, layered AGENTS.md
