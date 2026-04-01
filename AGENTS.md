# AGENTS.md — Harness Engineering Knowledge Base

> **Mục đích:** Dự án nghiên cứu tổng hợp kiến thức về **Harness Engineering** — lĩnh vực thiết kế toàn bộ hệ thống bao quanh LLM (context, tools, safety, control flow, observability). Tất cả tài liệu viết bằng Markdown, tham chiếu trực tiếp từ các paper trên [arxiv.org/list/cs/recent](https://arxiv.org/list/cs/recent).

---

## Cấu trúc dự án

```
harness/
├── AGENTS.md                        ← file này — hướng dẫn tổng quan cho agent
├── harness.md                       ← tài liệu gốc: định nghĩa, components, best practices, research landscape
├── ai-engineering-paradigms.md      ← so sánh Prompt Eng ⊂ Context Eng ⊂ Harness Eng
├── harness-components-roadmap.md    ← roadmap học 8 phases, ~100 topics (Phase 1→8) ✅ ALL COMPLETE
├── harness-papers.md                ← danh sách 41 papers liên quan (30 core + extended)
├── harness-papers-summary.md        ← tóm tắt chi tiết 8 core papers
├── harness-knowledge-base-index.md  ← ★ index toàn bộ KB: 26 docs, key insights, quick reference
├── papers/                          ← PDF gốc 8 core papers từ arxiv
│   ├── 01-meta-harness.pdf
│   ├── 02-natural-language-agent-harnesses.pdf
│   ├── 03-llm-readiness-harness.pdf
│   ├── 04-autoharness.pdf
│   ├── 05-agentic-harness-compilers.pdf
│   ├── 06-safety-harness-tracking-capabilities.pdf
│   ├── 07-vero-evaluation-harness.pdf
│   └── 08-neuroskill-neuroloop-harness.pdf
└── docs/                            ← 26 tài liệu chi tiết (01→26)
    ├── 01-system-prompt.md          ... 26-future-directions.md
    └── (xem harness-knowledge-base-index.md cho danh sách đầy đủ)
```

---

## Chủ đề cốt lõi

### Harness là gì?

```
coding agent = AI model + harness
```

**Harness** = toàn bộ code/infra bao quanh LLM — quyết định model nhìn thấy gì, làm được gì, không được làm gì, và vận hành ra sao. Bao gồm 5 layers:

| Layer | Nội dung |
|-------|----------|
| **Context Engineering** | System prompt, RAG, memory, tool definitions, compression |
| **Control Flow** | ReAct loop, multi-agent orchestration, hooks, skills |
| **Tools & Permissions** | Tool routing, MCP servers, permission tiers, sandboxing |
| **Validation & Safety** | Linters, type checkers, action verification, policy gates |
| **Observability & CI/CD** | Logging, tracing (OTel), quality gates, readiness scores |

### Quan hệ lồng nhau

```
Prompt Engineering ⊂ Context Engineering ⊂ Harness Engineering
```

### Key insight từ research

> **"Model nhỏ + harness tốt > model lớn thuần túy"**
> — AutoHarness (Google): Gemini-Flash + harness thắng Gemini-Pro và GPT-5.2-High

---

## 8 Core Papers (arxiv, Feb–Mar 2026)

| # | Paper | arxiv | Key contribution |
|---|-------|-------|-----------------|
| 1 | **Meta-Harness** (Stanford) | [2603.28052](https://arxiv.org/abs/2603.28052) | AI tự tìm harness tối ưu qua outer-loop code search |
| 2 | **NLAHs** (Tsinghua) | [2603.25723](https://arxiv.org/abs/2603.25723) | Biểu diễn harness bằng natural language thay vì code |
| 3 | **LLM Readiness Harness** | [2603.27355](https://arxiv.org/abs/2603.27355) | CI/CD quality gates + readiness scores |
| 4 | **AutoHarness** (Google) | [2603.03329](https://arxiv.org/abs/2603.03329) | LLM tự sinh code harness để chặn illegal actions |
| 5 | **llvm-autofix** | [2603.20075](https://arxiv.org/abs/2603.20075) | Domain-specific harness cho compiler bug fixing |
| 6 | **Safety Harness** (EPFL) | [2603.00991](https://arxiv.org/abs/2603.00991) | Type-system safety qua Scala 3 capture checking |
| 7 | **VeRO** | [2602.22480](https://arxiv.org/abs/2602.22480) | Evaluation harness — agent tối ưu agent khác |
| 8 | **NeuroSkill** | [2603.03212](https://arxiv.org/abs/2603.03212) | BCI-integrated harness, proactive dựa trên brain signals |

> Chi tiết từng paper → `harness-papers-summary.md`
> Danh sách đầy đủ 41 papers → `harness-papers.md`
> PDF gốc → `papers/`

---

## Nguồn tham khảo chính (ngoài arxiv)

| Nguồn | Nội dung |
|-------|----------|
| [Anthropic — Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps) | 3-agent architecture (Planner → Generator ↔ Evaluator) |
| [Anthropic — Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | Context resets, sprint contracts |
| [OpenAI — Harness engineering](https://openai.com/index/harness-engineering/) | 1M LOC, 0 manual code; garbage collection agents |
| [Martin Fowler — Harness Engineering](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html) | Harness = future service templates |
| [HumanLayer — Skill Issue](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents) | 6 levers: prompt, skills, tools, sub-agents, hooks, memory |
| [Louis Bouchard — The Missing Layer](https://www.louisbouchard.ai/harness-engineering/) | "Model is engine, context is fuel, harness is the rest of the car" |
| [Mitchell Hashimoto — AI adoption journey](https://mitchellh.com/writing/my-ai-adoption-journey) | Người đặt tên "harness engineering" (Feb 2026) |
| [LangChain — Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) | Chỉ đổi harness: ngoài Top 30 → Top 5 (TerminalBench 2.0) |
| [Karpathy](https://x.com/karpathy) | Định nghĩa Context Engineering: "LLM = CPU, context = RAM, bạn = OS" |
| [Cursor — Composer 2](https://arxiv.org/abs/2603.24477) | Model-harness co-training → 73.7 SWE-bench Multilingual |

---

## Quy ước làm việc

### Viết tài liệu mới

1. **Ngôn ngữ:** Tiếng Việt, thuật ngữ kỹ thuật giữ nguyên tiếng Anh
2. **Format:** Markdown (`.md`), lưu tại root `/home/hieptran/Desktop/harness/`
3. **Đặt tên file:** `kebab-case.md` (ví dụ: `context-window-management.md`)
4. **Cấu trúc bài viết:**
   - Heading `#` = tiêu đề chính
   - Quote block `>` = nguồn tham khảo, citations
   - Tables = so sánh, tổng hợp
   - Code blocks = diagrams (ASCII art), ví dụ code
   - Mỗi claim quan trọng → trích dẫn nguồn cụ thể (paper, blog, tác giả)

### Tham chiếu paper

- Luôn ghi **arxiv ID** dạng `[arxiv:XXXX.XXXXX](https://arxiv.org/abs/XXXX.XXXXX)`
- Nếu paper mới từ `https://arxiv.org/list/cs/recent` → thêm vào `harness-papers.md` đúng category
- Tóm tắt paper mới theo format trong `harness-papers-summary.md`: Problem → Method → Results → Key Insight

### Roadmap tracking

- File `harness-components-roadmap.md` chứa 8 phases, ~100 topics
- Status: `⬜` = chưa tìm hiểu, `✅` = đã hoàn thành
- Khi viết xong doc cho 1 topic → cập nhật status trong roadmap

### Khi tìm hiểu topic mới

1. Đọc roadmap (`harness-components-roadmap.md`) để biết topic nằm ở phase nào
2. Đọc `harness.md` để hiểu context tổng thể
3. Kiểm tra `harness-papers-summary.md` xem paper nào liên quan
4. Tìm paper mới trên arxiv nếu cần: `https://arxiv.org/list/cs/recent`
5. Viết doc mới → cập nhật roadmap status

---

## 5 Themes xuyên suốt (từ 8 core papers)

| # | Theme | Insight |
|---|-------|---------|
| 1 | **Harness ≠ Prompt** | Harness bao gồm context mgmt, tool orchestration, memory, validation — không chỉ system prompt |
| 2 | **Small model + good harness > large model** | Flash+Harness thắng Pro/GPT-5.2; Meta-Harness +7.7 điểm across models |
| 3 | **Code > Text cho harness** | Code-based harness mạnh hơn text-based (Meta-Harness, AutoHarness, Safety Harness) |
| 4 | **Observability & versioning** | Traces, CI gates, Git versioning là thiết yếu (LLM Readiness, VeRO) |
| 5 | **Safety qua structure** | Type system / action validation > model alignment (Safety Harness, AutoHarness) |
