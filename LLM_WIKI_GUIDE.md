# LLM Wiki — Hướng Dẫn Chi Tiết

> **Nguồn gốc:** [Andrej Karpathy's LLM Wiki Gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (4/4/2026, 5000+ ⭐, 2000+ forks)
>
> *"You never write the wiki yourself — the LLM writes and maintains all of it. You're in charge of sourcing, exploration, and asking the right questions."* — Karpathy

---

## Mục Lục

1. [Tổng Quan](#1-tổng-quan)
2. [Triết Lý Cốt Lõi](#2-triết-lý-cốt-lõi)
3. [Kiến Trúc 4 Lớp](#3-kiến-trúc-4-lớp)
4. [Reference Layer — Khi Nào & Như Thế Nào](#4-reference-layer--khi-nào--như-thế-nào)
5. [3 Operations Chính](#5-3-operations-chính)
6. [File Hệ Thống Đặc Biệt](#6-file-hệ-thống-đặc-biệt)
7. [Template & Format Chuẩn](#7-template--format-chuẩn)
8. [Session Protocol](#8-session-protocol)
9. [Các Implementation Từ Cộng Đồng](#9-các-implementation-từ-cộng-đồng)
10. [So Sánh LLM Wiki vs RAG](#10-so-sánh-llm-wiki-vs-rag)
11. [Source Provenance & Stale Detection](#11-source-provenance--stale-detection)
12. [Team Collaboration](#12-team-collaboration)
13. [Scaling & Giới Hạn](#13-scaling--giới-hạn)
14. [Tầm Nhìn Tương Lai](#14-tầm-nhìn-tương-lai)
15. [Quick Start](#15-quick-start)
16. [Tổng Kết So Sánh Implementations](#16-tổng-kết-so-sánh-implementations)

---

## 1. Tổng Quan

### LLM Wiki là gì?

LLM Wiki là một **pattern quản lý tri thức cá nhân/nhóm** sử dụng LLM. Thay vì bạn tự viết wiki, **LLM viết và duy trì toàn bộ** — bạn chỉ cung cấp nguồn liệu, đặt câu hỏi, và kiểm tra kết quả.

Nó **không phải** một sản phẩm hay tool cụ thể. Nó là một **workflow pattern** — một cách làm việc với LLM agent để xây dựng knowledge base tích lũy theo thời gian.

### Tại sao cần?

| Vấn đề hiện tại | LLM Wiki giải quyết |
|-----------------|---------------------|
| Mỗi session mới, AI quên hết | Wiki persist giữa sessions |
| Quyết định tuần trước bị chôn trong chat history | Mọi quyết định được compile vào wiki page |
| Docs rải rác 10 nơi, không biết bản nào mới nhất | Wiki là **single source of compiled truth** |
| Mỗi lần phải giải thích lại context | AI đọc wiki đầu session → hiểu ngay context |
| Kiến thức không tích lũy | Mỗi source mới enriches wiki → **compounding knowledge** |

### Phép ẩn dụ

```
Obsidian  = IDE
LLM      = Programmer  
Wiki     = Codebase
```

Bạn mở Obsidian một bên, LLM agent một bên. LLM sửa wiki dựa trên hội thoại, bạn browse kết quả real-time — theo dõi links, xem graph view, đọc các trang được cập nhật.

---

## 2. Triết Lý Cốt Lõi

### 5 Quy Tắc Bất Di Bất Dịch

#### 1. Compile-First — Không chỉ trả lời, mà compile

```
❌ Hỏi: "Giá PCBA là bao nhiêu?" → AI trả lời → bạn quên
✅ Hỏi: "Giá PCBA là bao nhiêu?" → AI trả lời VÀ viết vào wiki/pricing.md
```

Tri thức được **compile một lần**, sau đó **duy trì cập nhật** — không phải re-derive mỗi lần hỏi.

#### 2. Writeback Bắt Buộc — Mọi kết luận phải quay lại wiki

Nếu bạn đưa ra quyết định, phát hiện điều mới, hoặc giải quyết xung đột → nó **PHẢI** được ghi lại vào wiki page tương ứng. Không có ngoại lệ.

Không writeback = LLM sẽ lãng phí tokens re-derive cùng kết luận lần sau.

#### 3. Wiki Trước RAG

Dưới ~100 documents, LLM đọc trực tiếp markdown files **tốt hơn** vector search:
- Ít infrastructure hơn
- Ít hallucination hơn
- Dễ debug hơn
- Kết quả chính xác hơn

> *"Nếu raw files vẫn còn lộn xộn, RAG chỉ là tìm kiếm nâng cao trong đống rác."*

#### 4. Obsidian Thay Thế Được, Paradigm Thì Không

Tools đến rồi đi. Cái không thay đổi là:

```
LLM + Filesystem + Markdown + Manifests + Writeback
```

Obsidian chỉ là frontend `.md` — dùng VS Code, Vim, Typora đều được.

#### 5. Ideas > Code

```
raw/ (nguyên liệu thô)
  ↓  LLM compiles
wiki/ (tri thức đã compile — ĐÂY là thứ có giá trị nhất)
  ↓  LLM generates  
code/ (sản phẩm thực thi — KHÔNG phải source of truth)
```

Wiki chứa quyết định, formulas, constraints — **có giá trị hơn** code mà nó generate ra.

---

## 3. Kiến Trúc 4 Lớp

> **Lưu ý:** Kiến trúc gốc của Karpathy có 3 lớp (raw → wiki → schema). Layer 2 (Reference) là **mở rộng** giải quyết bài toán thực tế: dữ liệu structured chi tiết (API specs, DB schema, configs...) không phù hợp để compile vào wiki nhưng LLM cần truy cập khi làm việc.

```
raw/        ← Layer 1: nguồn gốc (immutable)
refs/       ← Layer 2: reference data (structured, chi tiết) ★ MỚI
wiki/       ← Layer 3: compiled knowledge (LLM viết)
schema/     ← Layer 4: conventions, rules
```

### Layer 1: Raw Sources (Immutable)

```
raw/
├── machine-learning/
│   ├── 2026-04-03-attention-is-all-you-need.md
│   └── 2026-04-05-transformer-survey.md
├── pricing/
│   ├── supplier-quote-v3.xlsx        ← binary, ngoài Git
│   └── 2026-04-01-cost-analysis.md
└── competitors/
    └── 2026-04-02-market-overview.md
```

**Quy tắc:**
- LLM **đọc** nhưng **KHÔNG BAO GIỜ** sửa raw files
- Đây là **bằng chứng gốc** (evidence)
- Naming convention: `YYYY-MM-DD-descriptive-slug.md` (kebab-case, max 60 ký tự)
- Nếu không biết ngày published → bỏ prefix date, dùng `Unknown` trong metadata
- Binary files (PDF, XLSX, images) → giữ **ngoài Git**, chỉ đăng ký trong manifest

**Metadata header mỗi raw file:**

```markdown
# {Title}

Source: {URL hoặc mô tả nguồn}
Collected: {YYYY-MM-DD}
Published: {YYYY-MM-DD hoặc Unknown}

---

{Nội dung gốc. Giữ nguyên text, chỉ dọn formatting noise.
KHÔNG viết lại ý kiến, KHÔNG thay đổi nghĩa.}
```

### Layer 2: Reference Data (Structured Detail) ★ MỚI

```
refs/
├── api-specs/                ← OpenAPI, GraphQL schema, gRPC proto
│   ├── openapi.yaml
│   ├── payments.yaml
│   └── error-codes.md
├── database/                 ← SQL schema, migrations, ER diagrams
│   ├── schema.sql
│   └── payments-tables.sql
├── configs/                  ← Environment variables, feature flags
│   └── env-variables.md
├── contracts/                ← 3rd party API contracts, webhook specs
│   └── payment-gateway-contract.md
├── diagrams/                 ← Sequence diagrams, architecture diagrams
│   └── payment-sequence.md
├── ui/                       ← Component specs, design tokens, Figma exports
│   └── design-tokens.md
├── test-fixtures/            ← Sample data, mock responses
│   └── sample-orders.json
└── runbooks/                 ← Step-by-step ops procedures
    └── deploy-checklist.md
```

**Tại sao cần layer riêng?**

| Vấn đề | Giải thích |
|---------|-----------|
| Compile vào wiki → mất detail | Wiki compile theo concept, tóm tắt logic. API specs cần **chính xác từng field, type, status code** — compile sẽ mất thông tin |
| Để trong raw → sai ngữ nghĩa | `raw/` là nguồn gốc immutable (articles, meeting notes). API specs **thay đổi liên tục** theo code — không phải evidence |
| LLM vẫn cần truy cập | Khi user hỏi "POST /payments cần gì?" → LLM phải đọc được specs chi tiết |

**Quy tắc:**

- **Con người hoặc tool** sở hữu layer này (không phải LLM)
- Cập nhật theo code/hệ thống thực tế (auto-generate từ code khi có thể)
- LLM **đọc** khi cần detail, nhưng **KHÔNG tự ý sửa** (trừ khi user yêu cầu)
- Naming convention: theo domain — `{domain}/{descriptive-name}.{ext}`
- Format linh hoạt: `.yaml`, `.sql`, `.json`, `.md`, `.proto` — tùy loại data

**So sánh 3 layers chứa data:**

| Tiêu chí | `raw/` | `refs/` | `wiki/` |
|----------|--------|---------|---------|
| **Ai sở hữu** | Con người | Con người / Tool | LLM |
| **Mutable?** | ❌ Không bao giờ sửa | ✅ Cập nhật theo hệ thống | ✅ LLM tạo/sửa/xóa |
| **Loại nội dung** | Evidence gốc (articles, notes) | Structured specs (API, DB, config) | Compiled knowledge (decisions, logic) |
| **Mức độ detail** | Nguyên bản, chưa xử lý | Chính xác, formal | Tổng hợp, giải thích |
| **Ví dụ** | Meeting transcript, paper PDF | `openapi.yaml`, `schema.sql` | "Tại sao dùng JWT?", "Payment flow" |
| **LLM quyền gì** | Chỉ đọc | Chỉ đọc | Đọc + Viết |

### Layer 3: Wiki (LLM-Generated)

```
wiki/
├── machine-learning/
│   ├── attention-mechanisms.md
│   └── transformer-architectures.md
├── pricing/
│   ├── cost-breakdown.md
│   └── supplier-comparison.md
├── index.md      ← Catalog toàn bộ wiki
└── log.md        ← Operation log (append-only)
```

**Quy tắc:**
- LLM **sở hữu hoàn toàn** layer này — tạo, sửa, xóa pages
- Chỉ **1 level** subdirectory (topic) — không nest sâu hơn
- Mỗi page focus vào **1 concept**, không phải 1 raw file
- Cross-references dùng relative links
- Khi source mới contradict wiki hiện tại → annotate disagreement với source attribution
- **Khi có `refs/` layer:** wiki page chứa overview + business logic, link đến `refs/` cho chi tiết exact (xem [Section 4](#4-reference-layer--khi-nào--như-thế-nào))

### Layer 4: Schema (Co-evolved)

File config (CLAUDE.md / AGENTS.md / .cursorrules) định nghĩa:
- Cấu trúc wiki
- Conventions
- Workflows (ingest, query, lint)
- Session protocol

Bạn và LLM **cùng phát triển** schema theo thời gian khi tìm ra cách tốt nhất cho domain cụ thể.

---

## 4. Reference Layer — Khi Nào & Như Thế Nào

### 4.1 Khi nào cần `refs/` layer?

| Dấu hiệu | Giải thích |
|-----------|-----------|
| Dự án có API documentation chi tiết (request/response/status codes) | Compile vào wiki sẽ mất field-level detail |
| Database schema phức tạp (20+ tables) | Wiki không nên chứa DDL statements |
| Tích hợp nhiều 3rd party services | Mỗi service có contract riêng, cần giữ nguyên format |
| Có config/env variables cần tra cứu chính xác | Sai 1 ký tự = bug, không thể "tóm tắt" |
| Team cần runbooks/playbooks cho ops | Step-by-step procedures cần chính xác, không nên compile |

**Khi nào KHÔNG cần:**
- Wiki chủ yếu chứa research/articles (dùng `raw/` + `wiki/` là đủ)
- Dự án nhỏ, ít structured data
- Personal knowledge base thuần (notes, learnings)

### 4.2 Cách wiki link đến refs

Mỗi wiki page có **Reference Block** ở cuối, trỏ đến `refs/`:

```markdown
# Payment Flow

## Overview
User thanh toán qua 3 bước: tạo order → redirect payment gateway → webhook confirm.
Timeout = 15 phút (quyết định ngày 2026-03-15, xem log.md#entry-042).

## Business Rules
- Chỉ hỗ trợ VND và USD
- Retry tối đa 3 lần khi webhook fail
- Refund phải qua approval flow (>500K VND cần manager approve)

## Why This Design
- JWT cho auth vì stateless, dễ scale across microservices
- Webhook thay vì polling vì giảm latency từ 30s → 2s
- 15 phút timeout dựa trên data: 95% users hoàn thành trong 8 phút

## Detailed References
> ⚠️ Các file dưới đây chứa **chi tiết implementation chính xác**.
> Wiki page này chỉ giải thích logic và quyết định.

| Loại | File | Mô tả |
|------|------|-------|
| API Spec | [refs/api-specs/payments.yaml](../refs/api-specs/payments.yaml) | Endpoints, request/response schema |
| DB Schema | [refs/database/payments-tables.sql](../refs/database/payments-tables.sql) | Tables, indexes, constraints |
| Error Codes | [refs/api-specs/error-codes.md](../refs/api-specs/error-codes.md) | Danh sách mã lỗi + handling |
| 3rd Party | [refs/contracts/payment-gateway-contract.md](../refs/contracts/payment-gateway-contract.md) | Gateway API contract |
| Sequence | [refs/diagrams/payment-sequence.md](../refs/diagrams/payment-sequence.md) | Chi tiết từng bước |

Raw: [raw/meetings/2026-03-15-payment-design.md](../raw/meetings/2026-03-15-payment-design.md)
Updated: 2026-04-01
```

### 4.3 Reference Resolution Protocol

Thêm vào **AGENTS.md / Schema layer** để LLM biết cách xử lý:

```markdown
# Reference Resolution Protocol

## Nguyên tắc phân chia
- wiki/ = source of truth cho **decisions & business logic** ("tại sao?", "flow ra sao?")
- refs/ = source of truth cho **implementation details** ("chính xác field nào?", "type gì?")
- Khi 2 nơi mâu thuẫn → refs/ wins cho details, wiki/ wins cho logic

## LLM Workflow khi trả lời câu hỏi
1. Đọc wiki/index.md → tìm pages liên quan
2. Đọc wiki page → nắm overview + business logic
3. Nếu câu hỏi cần exact details (fields, types, status codes, SQL columns):
   → Follow links trong "Detailed References" → đọc refs/ files
4. Trả lời kết hợp: logic từ wiki + detail từ refs
5. Cite cả 2: "Theo [Payment Flow](wiki/payments/payment-flow.md), 
   chi tiết request body tại [payments.yaml](refs/api-specs/payments.yaml#L45)"

## Quy tắc writeback khi refs thay đổi
1. refs/ file được cập nhật (API mới, schema mới)
2. LLM scan wiki pages có link đến refs file đó
3. Cập nhật wiki page: chỉ phần Overview/Business Rules nếu bị ảnh hưởng
4. KHÔNG copy detail từ refs vào wiki — giữ link, tránh duplicate
5. Refresh Updated date trong wiki page
```

### 4.4 Ví dụ: LLM xử lý câu hỏi end-to-end

```
User: "POST /payments request body cần những field gì?"

LLM thought process:
  1. Đọc wiki/index.md → thấy "payments" → wiki/payments/payment-flow.md
  2. Đọc wiki page → thấy overview: "3 bước: tạo order → redirect → webhook"
  3. Câu hỏi cần exact fields → follow link → refs/api-specs/payments.yaml
  4. Đọc payments.yaml → tìm POST /payments → extract request body schema

LLM answer:
  "POST /payments cần các fields sau:
   - amount (integer, required) — số tiền tính bằng đơn vị nhỏ nhất
   - currency (string, required) — "VND" hoặc "USD"  
   - order_id (string, required) — ID đơn hàng từ hệ thống
   - return_url (string, optional) — URL redirect sau thanh toán
   - metadata (object, optional) — dữ liệu tuỳ chỉnh
   
   Theo [payments.yaml](refs/api-specs/payments.yaml#L45).
   Business rule: chỉ hỗ trợ VND và USD (xem [Payment Flow](wiki/payments/payment-flow.md))."
```

```
User: "Tại sao timeout là 15 phút?"

LLM thought process:
  1. Câu hỏi về "tại sao" → wiki là source of truth
  2. Đọc wiki/payments/payment-flow.md → tìm phần "Why This Design"
  3. Không cần đọc refs/ (câu hỏi về logic, không về detail)

LLM answer:
  "Timeout 15 phút dựa trên data: 95% users hoàn thành thanh toán trong 8 phút.
   15 phút cho margin đủ rộng mà không giữ session quá lâu.
   Quyết định ngày 2026-03-15 (xem [log.md#entry-042])."
```

---

## 5. 3 Operations Chính

### 5.1 Ingest (Nạp nguồn)

```
User cung cấp URL/file/text
    ↓
Fetch → raw/{topic}/YYYY-MM-DD-slug.md
    ↓
Compile → wiki/{topic}/concept.md (tạo mới hoặc merge vào existing)
    ↓
Cascade Updates → scan wiki cho ripple effects
    ↓
Post-Ingest → update index.md + append log.md
```

**Chi tiết quy trình Compile:**

| Tình huống | Hành động |
|-----------|-----------|
| Cùng core thesis với article hiện có | **Merge** vào article đó, thêm source mới vào Raw field |
| Concept hoàn toàn mới | **Tạo** article mới, đặt tên theo concept (không theo raw file) |
| Span nhiều topics | Đặt ở topic phù hợp nhất, thêm **See Also** cross-references |
| Source mới **mâu thuẫn** với existing | Annotate disagreement với source attribution ở cả 2 nơi |

**Cascade Updates** — Sau khi compile article chính:
1. Scan articles trong cùng topic directory → cập nhật nếu bị ảnh hưởng
2. Scan `index.md` entries ở topics khác → cập nhật articles liên quan
3. Mỗi file được cập nhật → refresh Updated date
4. Archive pages **KHÔNG** cascade-update (chúng là point-in-time snapshots)

### 5.2 Query (Truy vấn)

```
User hỏi: "What do I know about X?"
    ↓
LLM đọc wiki/index.md → tìm pages liên quan
    ↓
LLM đọc những pages đó → synthesize answer
    ↓
Trả lời với citations [Article Title](wiki/topic/article.md)
    ↓
(Tùy chọn) User yêu cầu archive → lưu answer thành wiki page mới
```

**Quy tắc Query:**
- **Ưu tiên wiki content** hơn training knowledge
- Cite sources bằng markdown links
- **KHÔNG** tự ý viết file trừ khi user yêu cầu
- Khi archive: tạo page mới, KHÔNG merge vào existing articles

**Compounding Queries** (từ `llm-wiki-compiler`):
```
llmwiki query "What is attention?" --save
```
Answer trở thành wiki page mới → future queries dùng nó làm context → **knowledge compounds**.

### 5.3 Lint (Kiểm tra sức khỏe)

Chia 2 loại với quyền hạn khác nhau:

#### Deterministic Checks — Auto-fix

| Check | Hành động |
|-------|-----------|
| **Index consistency** | File có nhưng thiếu trong index → thêm entry. Entry trỏ file không tồn tại → đánh dấu `[MISSING]` |
| **Internal links** | Link trỏ sai path → tìm file cùng tên ở nơi khác → fix nếu unique match |
| **Raw references** | Link trong Raw field trỏ file không tồn tại → tìm + fix tương tự |
| **See Also** | Thêm cross-refs missing giữa articles liên quan. Xóa links đến files đã xóa |

#### Heuristic Checks — Chỉ Báo Cáo, KHÔNG Auto-fix

- Mâu thuẫn thực tế (factual contradictions) giữa các articles
- Claims đã lỗi thời bị sources mới supersede
- Thiếu conflict annotations khi sources disagree
- Orphan pages không có inbound links
- Thiếu cross-topic references
- Concepts được nhắc nhiều nhưng chưa có dedicated page
- Archive pages mà source articles đã thay đổi đáng kể sau khi archive

**Post-Lint:**
```markdown
## [2026-04-07] lint | 12 issues found, 8 auto-fixed
```

---

## 6. File Hệ Thống Đặc Biệt

### 5.1 index.md — Catalog Tri Thức

**Mục đích:** Điểm entry cho mọi query. LLM đọc index trước → tìm pages liên quan → drill vào.

**Format:**

```markdown
# Knowledge Base Index

## machine-learning

Concepts and techniques in machine learning and deep learning.

| Article | Summary | Updated |
|---------|---------|---------|
| [Attention Mechanisms](machine-learning/attention-mechanisms.md) | Core attention and self-attention in transformers | 2026-04-05 |
| [Transformer Architectures](machine-learning/transformer-architectures.md) | [Archived] Overview of encoder-decoder designs | 2026-04-03 |

## pricing

Cost analysis and supplier comparisons.

| Article | Summary | Updated |
|---------|---------|---------|
| [Cost Breakdown](pricing/cost-breakdown.md) | PCBA + assembly cost per unit at different volumes | 2026-04-07 |
```

**Quy tắc:**
- Cập nhật **mỗi lần ingest**
- Mỗi topic section có one-line description
- Archive entries prefix `[Archived]` trong Summary
- Updated date = lần cuối **knowledge content** thay đổi (không phải file timestamp)

### 5.2 log.md — Timeline Hoạt Động

**Mục đích:** Append-only record of operations — ingests, queries, lint passes.

**Format:**

```markdown
# Wiki Log

## [2026-04-07] ingest | Attention Mechanisms Deep Dive
- Updated: Transformer Architectures

## [2026-04-06] query-archive | Pricing Overview Q2 2026

## [2026-04-05] lint | 5 issues found, 3 auto-fixed

## [2026-04-04] ingest | Supplier Cost Analysis
```

**Mẹo:** Mỗi entry bắt đầu bằng prefix consistent `## [YYYY-MM-DD] operation | Title` → parseable bằng unix tools:
```bash
grep "^## \[" wiki/log.md | tail -5    # 5 entries gần nhất
grep "ingest" wiki/log.md | wc -l     # Tổng số ingests
```

### 5.3 current-status.md — Trạng Thái Hiện Tại (mở rộng từ Ss1024sS)

Dùng trong session protocol — AI đọc đầu session để biết project đang ở đâu:

```markdown
---
title: Current Status
source: session
created: 2026-04-04
tags: [status, meta]
status: current
---

## What's Done
- Ingested 15 articles on transformer architectures
- Cost breakdown compiled from 3 supplier quotes

## What's Next  
- Ingest competitor analysis reports
- Compile risk assessment page

## What's Blocked
- Waiting for updated Q2 pricing from Supplier B
```

---

## 7. Template & Format Chuẩn

### 6.1 Wiki Article Template

```markdown
# {Title}

Sources: {Author1, YYYY-MM-DD; Author2, YYYY-MM-DD}
Raw: [{source1}](../../raw/{topic1}/{filename1}.md); [{source2}](../../raw/{topic2}/{filename2}.md)

## Overview

{Một đoạn tóm tắt key points.}

## {Body Sections}

{Synthesize từ source material. KHÔNG copy verbatim — distill và reorganize.
Dùng blockquote sparingly cho original phrasing quan trọng.}

## See Also

- [Related Article](related-article.md)
- [Cross-Topic Article](../other-topic/article.md)
```

**Key rules:**
- Sources field: tên tác giả/tổ chức + date, semicolon-separated
- Raw field: markdown links đến raw/ files, semicolon-separated
- Relative paths từ `wiki/<topic>/` dùng `../../raw/<topic>/<file>.md` (2 levels up)

### 6.2 Archive Page Template (cho saved queries)

```markdown
# {Title}

Sources: [{Cited Article 1}](article1.md); [{Cited Article 2}](../other-topic/article2.md)
Archived: {YYYY-MM-DD}

## Overview

{Tóm tắt query và key findings.}

## {Body Sections}

{Câu trả lời đã synthesize. Page này là point-in-time snapshot —
sẽ KHÔNG được cascade-update khi source articles thay đổi.}

## See Also

- [Related Article](related-article.md)
```

**Key rules:**
- **Không có Raw field** (content đến từ wiki, không từ raw)
- Luôn **tạo page mới**, không merge vào existing articles
- Index entry prefix `[Archived]`

### 6.3 YAML Frontmatter (mở rộng từ Ss1024sS & atomicmemory)

```yaml
---
title: Page Title
summary: One-line description
sources:
  - supplier-quote-2026.md
  - market-analysis.md
source_hash: a1b2c3d4e5f67890
compiled_at: 2026-04-07T12:00:00Z
compiled_from: [src_a1b2c3d4e5, src_f6g7h8i9j0]
createdAt: 2026-04-04T00:00:00Z
updatedAt: 2026-04-07T00:00:00Z
tags: [pricing, analysis]
status: current
---
```

Frontmatter cho phép:
- **Provenance tracking** — biết page compile từ source nào
- **Stale detection** — so sánh `source_hash` với hash hiện tại của source
- **Obsidian rendering** — hiển thị metadata native
- **Automated validation** — scripts kiểm tra tự động

---

## 8. Session Protocol

### Bắt Đầu Session (auto, không cần confirm)

```
1. Đọc docs/wiki/index.md       → danh sách toàn bộ pages
2. Đọc docs/wiki/current-status.md → trạng thái hiện tại
3. Đọc docs/wiki/log.md          → lịch sử sessions gần đây
4. Đọc thêm wiki pages CHỈ KHI cần cho task hiện tại
```

> **KHÔNG đọc toàn bộ wiki upfront.** Session start chỉ ~2K tokens.

### Trong Lúc Làm Việc

- Quyết định mới → **cập nhật wiki page ngay lập tức**
- File mới nhận/tạo/reference → **đăng ký vào manifest trước khi proceed**
- Task hoàn thành → **update current-status.md**

### Kết Thúc Session

```
1. Append 1 dòng vào log.md: date | topic | key outcomes
2. Update current-status.md với state mới nhất
3. Nếu context sắp hết → generate CONTINUATION-SUMMARY.md
```

### Xử Lý Xung Đột

| Xung đột | Giải pháp |
|-----------|-----------|
| `current-status.md` conflicts với wiki page khác | Trust page cụ thể hơn → fix current-status |
| `log.md` thiếu entries trước session của bạn | KHÔNG đoán, chỉ append entry của mình |
| Hai wiki pages mâu thuẫn nhau | Flag cho user, resolve trước khi proceed |

### Token Budget

| Hoạt động | Chi phí |
|-----------|---------|
| Session start (3 files) | ~2K tokens |
| Đọc page on-demand | ~5K tokens |
| Writeback (small diffs) | Minimal |
| Structural checks (Python scripts) | **0 LLM tokens** |
| Full wiki audit | **Disaster recovery only** — không bao giờ cần nếu follow protocol |

---

## 9. Các Implementation Từ Cộng Đồng

### 8.1 Astro-Han/karpathy-llm-wiki ⭐42

**Dạng:** Agent Skill (SKILL.md) — tích hợp trực tiếp vào coding agent

**Cài đặt:**
```bash
npx add-skill Astro-Han/karpathy-llm-wiki
```

**Tương thích:** Claude Code, Cursor, Codex, tools hỗ trợ Agent Skills standard

**Điểm mạnh:**
- Skill definition chi tiết nhất — SKILL.md dài ~300 dòng
- Templates hoàn chỉnh (raw, article, archive, index)
- Lint implementation đầy đủ nhất (deterministic + heuristic checks)
- Cascade updates logic rõ ràng
- Conflict annotation workflow

**Cấu trúc:**
```
your-project/
├── raw/                    ← Immutable sources
│   └── {topic}/
│       └── YYYY-MM-DD-slug.md
├── wiki/                   ← Compiled knowledge
│   ├── {topic}/
│   │   └── concept-name.md
│   ├── index.md
│   └── log.md
└── SKILL.md                ← Skill definition
```

**Workflow:**
```
"Ingest this article: https://example.com/paper"
→ Fetch → raw/topic/2026-04-07-paper-title.md
→ Compile → wiki/topic/concept.md
→ Cascade update related articles
→ Update index.md + log.md

"What do I know about attention?"
→ Read index.md → find relevant pages → synthesize answer

"Lint my wiki"  
→ Auto-fix broken links, missing index entries
→ Report contradictions, orphans, stale content
```

### 8.2 atomicmemory/llm-wiki-compiler ⭐161

**Dạng:** CLI tool — standalone Node.js application

**Cài đặt:**
```bash
npm install -g llm-wiki-compiler
export ANTHROPIC_API_KEY=sk-...
```

**Điểm mạnh:**
- **Two-phase compilation pipeline** — Phase 1 extract ALL concepts, Phase 2 generate pages → loại bỏ order-dependence
- **Incremental compilation** — SHA-256 hash detection, chỉ compile sources thay đổi
- **Semantic dependency tracking** — phát hiện unchanged sources share concepts với changed sources → recompile cả 2
- **Compounding queries** — `--save` writes answer thành wiki page
- **Watch mode** — auto-recompile khi sources/ thay đổi
- **Concurrency** — page generation chạy parallel với `p-limit`
- **Lock protection** — tránh concurrent compilation conflicts

**Kiến trúc source code:**
```
src/
├── cli.ts              ← Commander CLI (ingest, compile, query, watch)
├── commands/
│   ├── ingest.ts       ← Fetch URL/file → sources/
│   ├── compile.ts      ← Orchestrate compilation
│   ├── query.ts        ← Query wiki + optional --save
│   └── watch.ts        ← File watcher + auto-recompile
├── compiler/
│   ├── index.ts        ← Main pipeline orchestrator
│   ├── prompts.ts      ← LLM prompts + concept extraction tool
│   ├── hasher.ts       ← SHA-256 change detection
│   ├── deps.ts         ← Semantic dependency tracking
│   ├── orphan.ts       ← Mark orphaned pages (deleted sources)
│   ├── resolver.ts     ← [[wikilink]] resolution
│   └── indexgen.ts     ← Auto-generate index.md
├── ingest/             ← URL/file fetching logic
└── utils/
    ├── llm.ts          ← Claude API wrapper
    ├── markdown.ts     ← Frontmatter, validation, slugify
    ├── state.ts        ← Persistent state (hash, concepts, compiledAt)
    ├── lock.ts         ← File-based locking
    ├── output.ts       ← Terminal output formatting
    ├── types.ts        ← TypeScript types
    └── constants.ts    ← Directory/file paths
```

**Compilation Pipeline chi tiết:**

```
1. Acquire lock (.llmwiki/lock)
2. Detect changes (SHA-256 hash vs saved state)
3. Find affected sources (unchanged but share concepts with changed)
4. Phase 1: Extract concepts for ALL sources to compile
   └── Claude API call with concept extraction tool
5. Late dependency check (new sources may extract concepts existing sources own)
6. Freeze failed extractions
7. Phase 2: Merge shared concepts across sources
   └── Multiple sources extract same concept → combine content → single page
8. Generate pages (concurrent with p-limit)
   └── Claude API call per concept → YAML frontmatter + markdown body
9. Persist source state (hash, concepts, compiledAt)
10. Orphan unowned frozen pages
11. Resolve interlinks ([[wikilinks]])
12. Generate index.md
13. Release lock
```

**Output format:**
```yaml
---
title: Knowledge Compilation
summary: Techniques for converting knowledge representations
sources:
  - knowledge-compilation.md
createdAt: "2026-04-05T12:00:00Z"
updatedAt: "2026-04-05T12:00:00Z"
---

Knowledge compilation refers to a family of techniques...

Related concepts: [[Propositional Logic]], [[Model Counting]]
```

### 8.3 Ss1024sS/LLM-wiki ⭐6

**Dạng:** Universal template + bootstrap script

**Cài đặt:**
```bash
# Option A: Nói AI làm
"Read https://github.com/Ss1024sS/LLM-wiki/blob/main/UNIVERSAL.md and set up the knowledge system for this project."

# Option B: Script
git clone https://github.com/Ss1024sS/LLM-wiki.git
python3 LLM-wiki/skills/knowledge-system-bootstrap/scripts/bootstrap_knowledge_system.py /path/to/project "My Project"

# Option C: Codex skill
Use $skill-installer to install https://github.com/Ss1024sS/LLM-wiki/tree/main/skills/knowledge-system-bootstrap
```

**Điểm mạnh:**
- **Multi-platform** — templates cho Claude Code, Codex, Cursor, Windsurf, ChatGPT
- **Bootstrap script** — generate 20 files trong 1 command (wiki structure, manifests, validation scripts, CI workflow, configs)
- **Validation scripts** — Python scripts zero-token:
  - `wiki_check.py` — structural integrity
  - `raw_manifest_check.py` — manifest consistency
  - `provenance_check.py` — source hash validation
  - `stale_report.py` — phát hiện wiki pages đã outdated
  - `delta_compile.py` — generate recompilation drafts
  - `ingest_raw.py` — auto-scan raw/, hash, dedup, register manifest
- **Playbook** — rationale đầy đủ (CN + EN), provenance roadmap
- **Manifest system** — CSV index cho raw files (không đưa binary vào Git)

**Cấu trúc:**
```
your-project/
├── docs/wiki/
│   ├── index.md
│   ├── log.md
│   ├── current-status.md
│   ├── project-overview.md
│   └── sources-and-data.md
├── manifests/
│   └── raw_sources.csv        ← Index of raw docs
├── scripts/
│   ├── wiki_check.py
│   ├── raw_manifest_check.py
│   ├── provenance_check.py
│   ├── stale_report.py
│   ├── delta_compile.py
│   ├── ingest_raw.py
│   └── version_check.py
├── CLAUDE.md / AGENTS.md / .cursorrules / .windsurfrules
└── raw/                       ← Ngoài Git
```

**Manifest format (`raw_sources.csv`):**

| Column | Mô tả |
|--------|--------|
| `source_id` | ID duy nhất (e.g. `src_001`) |
| `company` | Công ty/tổ chức |
| `vendor` | Nhà cung cấp |
| `kind` | Loại file (PDF, XLSX, image...) |
| `filename` | Tên file |
| `raw_rel_path` | Relative path trong raw/ |
| `status` | `new` → `compiled` → `archived` |
| `compiled_into` | Wiki page đích |
| `content_hash` | SHA-256 hash (cho provenance) |
| `notes` | Ghi chú |

---

## 10. So Sánh LLM Wiki vs RAG

```
┌─────────────────────────────────────────────────────────────────┐
│ RAG (Retrieval-Augmented Generation)                            │
│                                                                 │
│ query → vector search chunks → retrieve → answer → FORGET      │
│                                                                 │
│ • Mỗi câu hỏi re-discover relationships từ đầu                 │
│ • Không gì tích lũy                                             │
│ • Tốt cho ad-hoc retrieval trên corpus lớn                      │
├─────────────────────────────────────────────────────────────────┤
│ LLM Wiki (Compilation)                                          │
│                                                                 │
│ sources → compile → wiki → query → save → richer wiki → better  │
│                                                                 │
│ • Knowledge compiled một lần, kept current                      │
│ • Mỗi source mới enriches existing articles                     │
│ • Explorations compound — saved answers fuel future queries     │
│ • Persistent, browsable artifact                                │
└─────────────────────────────────────────────────────────────────┘
```

**Khi nào dùng gì:**

| Tiêu chí | LLM Wiki | RAG |
|----------|----------|-----|
| Số lượng docs | < ~100 (direct read) | Hàng nghìn+ |
| Tốc độ setup | 5 phút | Cần infra (vector DB, embeddings) |
| Knowledge compounds? | ✅ Yes | ❌ No |
| Persistent artifact? | ✅ Browsable wiki | ❌ Chỉ chunks in DB |
| Hallucination risk | Thấp (grounded trong files bạn sở hữu) | Trung bình (chunk retrieval có thể miss context) |
| Maintenance | LLM tự maintain | Cần re-index khi data thay đổi |

**Chúng bổ sung nhau:** Khi wiki grow lớn (1000+ pages), index.md overflow context window → thêm semantic search layer (OMEGA, LlamaIndex) **trên wiki** — vẫn dùng compilation pattern, chỉ thêm retrieval layer.

---

## 11. Source Provenance & Stale Detection

### Vấn đề

Wiki page nói "PCBA cost là 2.55 đồng" — nhưng:
- Số này đến từ file nào?
- File đó hiện tại vẫn chứa giá trị này?
- Kết luận này có còn valid?

### Giải pháp: Content Hash Tracking

```python
# Manifest thêm content_hash
source_id,filename,raw_rel_path,status,compiled_into,content_hash
src_001,quote-v3.xlsx,internal/quote-v3.xlsx,compiled,cost-breakdown.md,sha256:a1b2c3...

# Wiki page thêm provenance annotation
<!-- provenance: src_001@sha256:a1b2c3 -->
PCBA material cost = 2.55 đồng (5K manual labor)

# Query time validation
if current_hash(src_001) != stored_hash:
    mark_as_stale("PCBA material cost = 2.55 đồng")
    suggest_recompile(src_001, "cost-breakdown.md")
```

### Stale Detection Pipeline (zero LLM tokens)

```bash
# 1. Check provenance integrity
python3 scripts/provenance_check.py
# → Validates source_hash cho mỗi source-backed wiki page

# 2. Generate stale report
python3 scripts/stale_report.py
# → Liệt kê: fresh pages, stale pages, missing hashes, archived raw refs, new raw

# 3. Generate recompilation drafts (KHÔNG auto-rewrite)
python3 scripts/delta_compile.py --write-drafts
# → Tạo draft stubs cho stale pages với source_hash/compiled_at pre-filled
# → CHỈ起草, không tự ý sửa wiki
```

### Khi nào cần Provenance?

- Wiki > 20 pages
- Raw files thường xuyên update (bảng giá, tài liệu khách hàng)
- Multi-person collaboration
- Đã từng bị knowledge stale "cắn"

---

## 12. Team Collaboration

### 5 Quy Tắc Collaboration

#### 1. Một session, một primary page owner

Đừng để 2 người freestyle-edit cùng 1 deep wiki page. `current-status.md` thì ai cũng có thể touch.

#### 2. Page cụ thể > Page tổng hợp

`current-status.md` conflict với `pricing.md` → trust `pricing.md` (có source backing rõ hơn) → fix `current-status.md`.

#### 3. `log.md` chỉ append, không wash lại

Mỗi người chỉ viết entry của mình. KHÔNG sửa entry của người khác (trừ typo).

#### 4. Conflict resolution dựa trên source, không dựa cảm tính

Git merge conflict → giữ version có source backing rõ hơn → hand-craft thành 1 bản clean narrative.

#### 5. Sau mỗi merge, PHẢI rerun checks

```bash
python3 scripts/wiki_check.py
python3 scripts/raw_manifest_check.py
python3 scripts/provenance_check.py    # nếu đã enable provenance
```

Wiki broken sau merge = merge chưa xong.

### Git Best Practices

```
GitHub repo (versioned):
├── code/
├── docs/wiki/        ← compiled knowledge
├── manifests/        ← raw file index (CSV)
├── scripts/          ← validation scripts
└── AGENTS.md

Local (KHÔNG push):
├── raw/              ← binary source files
└── .llmwiki/         ← compilation state
```

---

## 13. Scaling & Giới Hạn

### Thang Hoạt Động

| Scale | Approach | Notes |
|-------|----------|-------|
| 0-50 pages | `index.md` trực tiếp | LLM đọc index → tìm page → đọc page |
| 50-100 pages | `index.md` + tag filtering | Summary 1 dòng giúp LLM skip irrelevant pages |
| 100-500 pages | Index + topic-level sub-indexes | Chia index thành topic indexes |
| 500+ pages | **Cần semantic search layer** | OMEGA, LlamaIndex, QMD (BM25 + vector + LLM reranking) |
| 1000+ pages | RAG trên wiki | Embeddings + retrieval, nhưng wiki vẫn là compiled artifact |

### Giới Hạn Đã Biết

1. **Formation problem** — Cái gì xứng đáng trở thành wiki page vs noise? Chưa có mechanism tự động. Hiện tại dựa vào rules ("mọi kết luận writeback"), nhưng thiếu feedback loop đánh giá entry nào thực sự hữu ích.

2. **Evaluation metric** — Không có equivalent của `val_bpb`. Evolution proposes changes nhưng không biết chúng có hữu ích không.

3. **Data provenance at scale** — Khi nhiều agents share info giữa wikis, tracing "contamination" rất khó. Giải pháp: git branches per ingestion (từ `ap0phasi`).

4. **Trust** — Wiki pages tự rewrite → cần human audit checkpoints cho team-scale. Non-negotiable trước khi thay thế Confluence.

5. **Context window limits** — Claude 200K tokens ≈ vài chục nghìn words. Đủ cho most personal wikis, nhưng enterprise-scale cần chunking strategy.

---

## 14. Tầm Nhìn Tương Lai

### Tier 1: Automated Collector (đang hoạt động)

Bạn đọc article, xem video, save PDF → agent tự động ingest, extract key ideas, tag, link, file. Passive accumulation. **Formation problem** là blocker chính.

### Tier 2: Automated Context Assembly (khả thi)

Trước meeting/coding/writing → agent query wiki, compile tailored briefing: "đây là tất cả những gì bạn từng đọc về topic này, person này, codebase này." **Retrieval scaling** là blocker.

### Tier 3: Confluence Replacement (tham vọng)

Team-scale wiki: agents ingest decisions, meeting notes, architecture docs, post-mortems tự động. Wiki stays current vì agents update khi work happens. **Trust** là blocker — cần human audit checkpoints, không cho phép silent rewrites.

### Tier 4: Multi-Agent Knowledge Negotiation (nghiên cứu)

Từ DPC Messenger project — multiple agents + humans build, challenge, validate shared understanding. Knowledge commits qua multi-party consensus voting (75% threshold). RSA-PSS signed commits với SHA256 chain hashes — tamper-proof DAG.

---

## 15. Quick Start

### Cách Nhanh Nhất (5 phút)

```bash
# 1. Tạo thư mục wiki
mkdir -p ~/my-wiki/raw ~/my-wiki/wiki

# 2. Tạo index.md
echo "# Knowledge Base Index" > ~/my-wiki/wiki/index.md

# 3. Tạo log.md
echo "# Wiki Log" > ~/my-wiki/wiki/log.md

# 4. Mở agent (Claude Code, Amp, Pi, Codex...)
cd ~/my-wiki

# 5. Nạp nguồn đầu tiên
# Nói agent: "Ingest this article: https://example.com/article"

# 6. Hỏi wiki
# "What do I know about [topic]?"

# 7. Kiểm tra sức khỏe
# "Lint my wiki"
```

### Dùng Agent Skill (Astro-Han)

```bash
npx add-skill Astro-Han/karpathy-llm-wiki
# Sau đó nói agent: "Ingest this: https://example.com"
```

### Dùng CLI Tool (atomicmemory)

```bash
npm install -g llm-wiki-compiler
export ANTHROPIC_API_KEY=sk-ant-...

llmwiki ingest https://en.wikipedia.org/wiki/Attention
llmwiki compile
llmwiki query "What is attention?" --save
llmwiki watch    # auto-recompile khi sources/ thay đổi
```

### Dùng Bootstrap Script (Ss1024sS)

```bash
git clone https://github.com/Ss1024sS/LLM-wiki.git
python3 LLM-wiki/skills/knowledge-system-bootstrap/scripts/bootstrap_knowledge_system.py /path/to/project "My Project" --dry-run
python3 LLM-wiki/skills/knowledge-system-bootstrap/scripts/bootstrap_knowledge_system.py /path/to/project "My Project"
```

---

## 16. Tổng Kết So Sánh Implementations

| Tiêu chí | Karpathy (gốc) | Astro-Han | atomicmemory | Ss1024sS |
|----------|----------------|-----------|--------------|----------|
| **Loại** | Idea file | Agent Skill | CLI tool | Template + Script |
| **Stars** | 5000+ | 42 | 161 | 6 |
| **Setup time** | Manual | `npx add-skill` (1 min) | `npm install -g` (2 min) | Script (3 min) |
| **Platforms** | Any | Claude/Cursor/Codex | Anthropic only | 5 platforms |
| **Incremental compile** | Concept | ✅ | ✅ (SHA-256) | Manual |
| **Query --save** | Concept | ✅ (archive) | ✅ | Manual |
| **Watch mode** | ❌ | ❌ | ✅ | ❌ |
| **Lint** | Concept | ✅ (full) | ❌ | ❌ |
| **Cascade updates** | Concept | ✅ | ✅ (semantic deps) | Manual |
| **Provenance** | ❌ | ❌ | Page-level (frontmatter) | ✅ (source_hash) |
| **Stale detection** | ❌ | ❌ | Hash-based | ✅ (stale_report.py) |
| **Manifest system** | ❌ | ❌ | ❌ | ✅ (CSV) |
| **Validation scripts** | ❌ | ❌ | ❌ | ✅ (6 scripts, 0 tokens) |
| **Multi-person** | ❌ | ❌ | Lock-based | ✅ (5 rules) |
| **Session protocol** | ❌ | ❌ | ❌ | ✅ (auto) |
| **Ngôn ngữ** | Markdown | Markdown | TypeScript | Python |
| **Khi nào dùng** | Hiểu concept | Personal wiki + agent | Automated compilation | Team project + CI |

---

## Tài Liệu Tham Khảo

| Nguồn | Link |
|-------|------|
| Karpathy's LLM Wiki Gist | [gist.github.com/karpathy/442a6bf555914893e9891c11519de94f](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) |
| Astro-Han/karpathy-llm-wiki | [github.com/Astro-Han/karpathy-llm-wiki](https://github.com/Astro-Han/karpathy-llm-wiki) |
| atomicmemory/llm-wiki-compiler | [github.com/atomicmemory/llm-wiki-compiler](https://github.com/atomicmemory/llm-wiki-compiler) |
| Ss1024sS/LLM-wiki | [github.com/Ss1024sS/LLM-wiki](https://github.com/Ss1024sS/LLM-wiki) |
| MindStudio Blog | [mindstudio.ai/blog/andrej-karpathy-llm-wiki](https://www.mindstudio.ai/blog/andrej-karpathy-llm-wiki-knowledge-base-claude-code/) |
| Dume.ai Blog | [dume.ai/blog/what-is-andrej-karpathys-llm-wiki](https://www.dume.ai/blog/what-is-andrej-karpathys-llm-wiki-how-to-get-the-same-results-without-code-using-dume-cowork) |
| OMEGA Memory (semantic search) | [github.com/omega-memory/omega-memory](https://github.com/omega-memory/omega-memory) |

---

*Tài liệu này được tổng hợp ngày 7/4/2026 từ 6 nguồn chính. Nội dung phản ánh state of the art của LLM Wiki pattern tính đến thời điểm viết.*
