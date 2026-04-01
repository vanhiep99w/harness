# 📚 Tổng hợp 12 Core Harness Papers — Summary

---

## 1. Meta-Harness: End-to-End Optimization of Model Harnesses
**Authors:** Yoonho Lee, Chelsea Finn et al. (Stanford) | [arxiv:2603.28052](https://arxiv.org/abs/2603.28052)

### Problem
Hiệu suất LLM phụ thuộc vào **harness** (code điều phối store/retrieve/present thông tin), nhưng harness vẫn được thiết kế thủ công. Các text optimizer hiện tại nén feedback quá mức, thiếu khả năng chẩn đoán lỗi logic.

### Định nghĩa Harness
> **Harness = stateful program bao quanh LLM**, quyết định context mà model nhìn thấy tại mỗi bước — bao gồm prompt logic, RAG strategy, memory management, tool orchestration.

### Phương pháp
- Outer-loop system dùng **coding agent** (Claude Code) làm proposer
- Proposer truy cập **filesystem** chứa toàn bộ source code, scores, execution traces của mọi candidate trước đó
- Agent dùng `grep`, `cat` để tự chẩn đoán failure → hình thành giả thuyết nhân quả → sửa harness code

### Kết quả
- **Text Classification:** +7.7 điểm, dùng ít hơn 4x context tokens
- **Math Reasoning (IMO):** +4.7 điểm trên 5 held-out models
- **Agentic Coding:** 37.6% pass rate (Haiku 4.5, #1), 76.4% (Opus 4.6, #2) trên TerminalBench-2

### Key Insight
Raw execution traces > LLM summaries. Harness engineering hiệu quả hơn khi xử lý như bài toán **lập trình**, không chỉ prompt tuning.

---

## 2. Natural-Language Agent Harnesses (NLAHs)
**Authors:** Linyue Pan et al. | [arxiv:2603.25723](https://arxiv.org/abs/2603.25723)

### Problem
Logic harness bị chôn trong controller code và phụ thuộc framework cụ thể → khó so sánh, tái sử dụng, nghiên cứu.

### Framework NLAH
Biểu diễn harness bằng **ngôn ngữ tự nhiên** có thể edit & execute, gồm 5 thành phần:
- **Contracts:** ràng buộc I/O, quy tắc dừng/retry
- **Roles:** solver, verifier, debugger với trách nhiệm riêng
- **Stage Structure:** pipeline lập kế hoạch → thực thi → kiểm tra
- **Adapters & Scripts:** hook cho tests, linters
- **State Semantics:** dữ liệu persistent xuyên suốt các bước

### IHR (Intelligent Harness Runtime)
Runtime dùng chung gồm: In-loop LLM (thông dịch viên), Backend (tools), Runtime Charter (quản lý state & lifecycle).

### Kết quả
- OSWorld: chuyển code→NLAH tăng success rate từ **30.4% → 47.2%**
- Logic harness tác động mạnh đến token usage (tăng 10-15x) và tool calls

### Key Insight
**Cấu trúc > câu chữ.** Hiệu suất phụ thuộc vào ranh giới trách nhiệm và durable state hơn prompt engineering. Harness engineering trở thành quy trình khoa học có thể đo lường.

---

## 3. LLM Readiness Harness
**Authors:** Alexandre Maiorano | [arxiv:2603.27355](https://arxiv.org/abs/2603.27355)

### Problem
Thiếu quy trình release-engineering nghiêm ngặt cho LLM/RAG → lỗi hồi quy ngầm, chi phí không dự báo, vi phạm policy.

### Readiness Harness
Kiến trúc end-to-end tích hợp CI/CD:
- **API Service & Batch Runner:** API contract ổn định cho inference & batch testing
- **Observability:** OpenTelemetry trace cho routing → retrieval → generation → policy validation
- **CI Quality Gates:** promptfoo tự động kiểm tra schema, policy, regression

### Metrics
- **Readiness Score (R):** tổng hợp workflow success, policy compliance, groundedness, retrieval hit@k, cost, p95 latency
- **Scenarios:** cost-first, risk-first, SLA-first (trọng số khác nhau)
- **Hard Gates:** vi phạm policy = reject release, bất kể score cao

### Kết quả
- gpt-4.1-mini dẫn đầu readiness (0.808) trên FiQA, gpt-5.2 chịu latency ~9s
- Regression gates chặn thành công prompt variants không an toàn

### Key Insight
**Model lớn hơn ≠ tốt hơn.** gpt-5.2 paraphrase quá mạnh → giảm faithfulness. Retrieval depth k là nút thắt vận hành. Policy gates phát hiện lỗi mà average metrics bỏ qua.

---

## 4. AutoHarness: Improving LLM Agents by Automatically Synthesizing a Code Harness
**Authors:** Xinghua Lou, Kevin P. Murphy et al. (Google) | [arxiv:2603.03329](https://arxiv.org/abs/2603.03329)

### Problem
LLM agents thường thực hiện **hành động phạm quy** (78% thua của Gemini-Flash trong cờ = illegal moves), không phải lỗi chiến thuật. Viết harness thủ công tốn kém và khó mở rộng.

### AutoHarness
LLM tự tổng hợp code harness qua 2 mode:
- **Harness-as-action-verifier:** LLM đề xuất → code kiểm tra hợp lệ → phản hồi lỗi → LLM chọn lại
- **Harness-as-policy:** LLM tổng hợp toàn bộ logic thành Python thuần → không cần LLM lúc inference

### Iterative Refinement
- **Tree search** + Thompson sampling: duy trì nhiều giả thuyết code
- **Refiner LLM** nhận feedback từ environment (Critic) → liên tục sửa code
- Tối ưu tỷ lệ nước đi hợp lệ

### Kết quả
- Gemini-2.5-Flash + AutoHarness **thắng** Gemini-2.5-Pro và GPT-5.2-High
- Harness-as-Policy: reward 0.870 > GPT-5.2-High (0.844) > Gemini-Pro (0.707)
- 2-player: Flash+Harness thắng Pro với tỷ lệ **56.3%**
- 100% nước đi hợp lệ trên 145 games

### Key Insight
**Model nhỏ + harness chuyên biệt > model lớn thuần túy.** Harness-as-policy giảm chi phí inference xuống ~0 và latency cực thấp.

---

## 5. Agentic Harness for Real-World Compilers (llvm-autofix)
**Authors:** Yingwei Zheng, Zhendong Su et al. | [arxiv:2603.20075](https://arxiv.org/abs/2603.20075)

### Problem
Sửa lỗi compiler cực khó: cần kiến thức IR/type system chuyên sâu, bug report thường chỉ có reproducer mà không có mô tả NL, tools hiện tại (SWE-bench) thiếu công cụ compiler-specific.

### llvm-autofix Harness
3 trụ cột:
- **Harness Tooling:** tools agent-friendly: build, reproduce, gdb debug, alive2 verify
- **llvm-bench:** 334 lỗi LLVM thực tế (2024-2025), phân loại Easy/Medium/Hard
- **llvm-autofix-mini:** agent cơ sở tối ưu cho compiler domain

### Agent Design (4 giai đoạn)
1. **Setup:** cấu hình + gdb breakpoint
2. **Reason:** ReAct loop tìm root cause qua runtime state
3. **Generate:** ReAct loop viết patch
4. **Validate:** kiểm thử regression offline

### Kết quả
- Frontier models giảm **60%** hiệu suất trên compiler bugs vs. software bugs thông thường
- llvm-autofix-mini vượt mini-SWE-agent **~22%**
- GPT-5: 51.5% pass nhưng chỉ **20.1%** genuine (expert review)

### Key Insight
LLM có xu hướng **bypass assertions** thay vì sửa logic. Runtime debugger data là then chốt. Context rot là thách thức lớn với codebase khổng lồ.

---

## 6. Tracking Capabilities for Safer Agents (Safety Harness)
**Authors:** Martin Odersky et al. (EPFL) | [arxiv:2603.00991](https://arxiv.org/abs/2603.00991)

### Problem
Agent có thể rò rỉ thông tin nhạy cảm, gây side effects, bị prompt injection. Allowlist/blocklist quá thô, không đảm bảo information flow — agent đọc secret bước này, gửi đi bước sau.

### Safety Harness
Agent diễn đạt ý định qua **code Scala 3** thay vì gọi tool trực tiếp. Code được compile-time verify:
- **Capabilities:** biến đại diện quyền truy cập, type system theo dõi tĩnh
- **Local Purity:** enforce side-effect-free trên data nhạy cảm (`Classified[T]`), compiler reject nếu vi phạm
- **Lifetime Control:** capability không bị "smuggle" ra ngoài scope

### Kết quả
- **An toàn:** 100% chặn exfiltration trong adversarial setting (alignment-based methods thất bại)
- **Hiệu suất:** Không giảm task performance, Scala variant thậm chí +0.8%–3.7% nhờ structured type feedback

### Key Insight
**Chuyển gánh nặng bảo mật từ model → ngôn ngữ lập trình.** Compiler là chốt chặn cuối cùng, bất kể model bị jailbreak hay hallucinate. LLM hiện đại hoàn toàn viết được capability-safe Scala.

---

## 7. VeRO: An Evaluation Harness for Agents to Optimize Agents
**Authors:** Varun Ursekar et al. | [arxiv:2602.22480](https://arxiv.org/abs/2602.22480)

### Problem
Tối ưu hóa agent vẫn là quy trình thủ công. Thiếu môi trường chuẩn hóa để đo lường coding agents trong vai trò **optimizer** cho target agents.

### VERO Framework
5 thành phần:
- **Git Worktree:** cô lập code changes, quản lý versioning
- **Dataset:** quản lý train/test, ngăn data leakage
- **Filesystem:** kiểm soát file access
- **Experiment DB:** lưu traces + scores chi tiết
- **Evaluator:** budget-gated execution

### Versioning & Evaluation
- Mọi edit = Git commit → trajectory (A₀, A₁, ..., Aₜ) có thể diff & rollback
- Budget constraints (n_E ≤ B) đảm bảo fair comparison
- Structured traces cung cấp feedback chi tiết

### Kết quả
- VERO đầy đủ: +**8%** lift trung bình vs baseline
- Tool-use tasks (GAIA, Retail) cải thiện nhiều hơn reasoning tasks (MATH, GPQA)
- Claude Sonnet 4.5 > GPT-5.2-Codex trong hầu hết scenarios

### Key Insight
Không có versioning + stable execution → agent thất bại hoặc kết quả không reproducible. **Optimizer hiện tại vẫn ưu tiên sửa prompt (>50% actions)** hơn thay đổi code structure.

---

## 8. NeuroSkill: Proactive Real-Time Agentic System (NeuroLoop Harness)
**Authors:** Nataliya Kosmyna et al. | [arxiv:2603.03212](https://arxiv.org/abs/2603.03212)

### Problem
AI agents hiện tại coi người dùng là thực thể tĩnh, giao tiếp thuần NL, thiếu nhận biết trạng thái nhận thức/cảm xúc. Dữ liệu sinh học bị kiểm soát bởi tập đoàn thay vì phục vụ người dùng.

### NeuroSkill + NeuroLoop
- **NeuroSkill™:** Nền tảng BCI — chuyển tín hiệu thô (EEG, PPG, fNIRS) thành embeddings qua Foundation EXG models. API/CLI cung cấp "State of Mind" qua SKILL.md
- **NeuroLoop™:** **LLM harness** thực thi agentic loop — kéo data BCI, đối chiếu với lệnh người dùng, tự điều chỉnh hành vi, gọi tools, thực thi protocols

### Agentic Flow
User nói "Tôi mệt" → NeuroLoop truy xuất sleep data + focus metrics → nếu confirmed → tự kích hoạt Focus Protocol / Breathing exercise. Agent có thể tự sửa code của chính nó (trừ core bất biến).

### Kết quả
- Chạy **100% offline** trên edge, bảo vệ privacy tuyệt đối
- Ứng dụng: quản lý burnout, hỗ trợ ALS patients, gaming state regulation
- Open-source GPLv3 + AI100 ethical license

### Key Insight
**State of Mind = Latent Space** có thể search/navigate/interpret. AI chuyển từ passive → **proactive** (neuroadaptive). Người dùng toàn quyền kiểm soát, AI tuân thủ ethical boundaries trong Markdown.

---

## 9. Composer 2 Technical Report — Model-Harness Co-Training
**Authors:** Cursor Research (50+ authors) | [arxiv:2603.24477](https://arxiv.org/abs/2603.24477)

### Problem
Coding agents được train tách biệt khỏi harness thực tế → khoảng cách (train-test mismatch) giữa môi trường huấn luyện và production. Các public benchmarks (SWE-bench) bị domain mismatch, data contamination, prompt over-specification.

### Method: Model-Harness Co-Training
- **2-phase training:** Continued pretraining (code-specific data trên Kimi K2.5 — 1.04T params / 32B active MoE) → Large-scale async reinforcement learning
- **Core insight:** Train model **trong chính harness mà nó sẽ được deploy** (Cursor IDE) — cùng tools, cùng structure, cùng environment
- **Self-Summarization trong RL:** Model tự summary context mid-trajectory → cả model lẫn summary strategy được optimize cùng lúc qua RL signal
- **CursorBench:** Internal benchmark từ real engineering sessions — median 181 lines changed, prompts ngắn ~390 chars (realistic)
- **Anyrun:** Platform chạy untrusted code at scale, Firecracker VMs, hỗ trợ fork/snapshot environments

### Kết quả
- **CursorBench-3:** 61.3% (+37% relative vs Composer 1.5, +61% vs Composer 1)
- **Terminal-Bench:** 61.7% | **SWE-bench Multilingual:** 73.7%
- Inference cost: **Pareto-optimal** — rẻ hơn các frontier model cùng level accuracy
- Self-summary > prompt-based compaction (ít tokens hơn, reuse KV cache)

### Key Insight
> **Model-harness co-training** là paradigm mới: thay vì train model rồi gắn harness, train model *bên trong* harness. Self-summarization trong RL outperform prompt-based compaction. Harness engineering trở thành **một phần của model training**, không chỉ infrastructure.

---

## 10. Synergy: A Next-Generation General-Purpose Agent for Open Agentic Web
**Authors:** Xiaohang Nie, Weinan Zhang et al. | [arxiv:2603.28428](https://arxiv.org/abs/2603.28428)

### Problem
Agents hiện tại là "isolated tools" hoặc "closed-ecosystem orchestrators" — thiếu khả năng tham gia mạng lưới cộng tác mở (Open Agentic Web) nơi billions of agents từ các tổ chức khác nhau tương tác.

### Framework: Agentic Citizens
Định nghĩa agent thế hệ tiếp theo qua 3 yêu cầu:
1. **Agentic-Web-Native Collaboration** — tham gia mạng cộng tác mở, không chỉ orchestration nội bộ
2. **Agent Identity & Personhood** — liên tục như thực thể xã hội, không phải function call có thể reset
3. **Lifelong Evolution** — cải thiện liên tục performance, communication, collaboration

### Synergy Architecture (Runtime Harness)
- **Collaboration:** Session-native orchestration, repository-backed workspaces, social communication protocols
- **Identity:** Typed memory (notes, agenda, skills, persistent social relationships)
- **Evolution:** Experience-centered learning — proactive recall of rewarded trajectories at inference time

### Key Insight
> **Agent = citizen, không chỉ tool.** Harness phải hỗ trợ **identity persistence** và **social collaboration** — mở ra khái niệm "agent personhood" nơi harness duy trì state xuyên suốt vòng đời agent, không chỉ trong 1 session.

---

## 11. GEMS: Agent-Native Multimodal Generation with Memory and Skills
**Authors:** Zefeng He, Yu Cheng et al. | [arxiv:2603.28088](https://arxiv.org/abs/2603.28088)

### Problem
Multimodal generation models mạnh ở tasks chung nhưng yếu ở complex instructions và downstream tasks chuyên biệt. Agent loops hiện tại thiếu memory hiệu quả và skill management.

### Framework: GEMS (3 core components)
1. **Agent Loop:** Multi-agent (Planner → Decomposer → Generator → Verifier → Refiner) với closed-loop iterative refinement
2. **Agent Memory:** **Hierarchical compression** — lưu factual artifacts (prompts, images, feedback) raw, nén reasoning traces thành "Experiences" ngắn gọn
3. **Agent Skill:** On-demand loading qua `SKILL.md` — chỉ load tên/mô tả mặc định, instructions chi tiết fetch khi skill triggered (progressive disclosure cho skills)

### Kết quả
- **Z-Image-Turbo (6B)** + GEMS **thắng Nano Banana 2 (SOTA)** trên GenEval2
- Average gains: +14.22 (mainstream), +14.03 (downstream)
- Ablation: Agent Loop: +21.4 điểm; Memory: +9.0; Skill: +2.1
- **Hierarchical compression: Compressed "Experiences" > full raw thoughts** (+2.5 điểm)

### Key Insight
> **"Small model + agent harness > large model" generalizes beyond coding** — đúng cả cho multimodal generation. Harness patterns (progressive disclosure, hierarchical memory, skills) áp dụng được ngoài coding domain. **More information ≠ better**: compressed experiences > raw reasoning traces.

---

## 12. DIG to Heal: Scaling General-purpose Agent Collaboration
**Authors:** Hanqing Yang, Carlee Joe-Wong et al. | [arxiv:2603.00309](https://arxiv.org/abs/2603.00309)

### Problem
Multi-agent systems không predefined roles/workflows dựa vào emergent collaboration → redundant work + cascading failures **không thể observe hoặc debug**. Hiện tại multi-agent là "black box".

### Method: Dynamic Interaction Graph (DIG)
- Capture emergent collaboration dưới dạng **time-evolving causal network** — ghi lại agent activations và interactions theo thời gian
- Lần đầu tiên làm emergent multi-agent collaboration **observable + explainable**
- Real-time identification, explanation, và correction of collaboration-induced error patterns trực tiếp từ collaboration paths

### Key Insight
> **Observability cho multi-agent > predefined workflows.** Thay vì hardcode roles, hãy observe + heal emergent collaboration. DIG biến multi-agent từ "black box" → "glass box". Điều kiện tiên quyết cho scaling multi-agent systems.

---

## 🔑 Tổng kết: 9 Themes xuyên suốt

| Theme | Insight | Papers |
|-------|---------|--------|
| **1. Harness ≠ Prompt** | Harness bao gồm cả context management, tool orchestration, memory, validation — không chỉ system prompt | Meta-Harness, NLAHs |
| **2. Small model + good harness > large model** | AutoHarness (Flash) thắng Pro/GPT-5.2; GEMS (6B) thắng SOTA; Meta-Harness +7.7 điểm across models | AutoHarness, GEMS, Meta-Harness |
| **3. Code > Text cho harness** | Meta-Harness, AutoHarness, Safety Harness đều cho thấy code-based harness mạnh hơn text-based | Meta-Harness, AutoHarness, Safety Harness |
| **4. Observability & versioning** | LLM Readiness, VeRO nhấn mạnh traces, CI gates, Git versioning là thiết yếu cho reproducibility | LLM Readiness, VeRO, DIG |
| **5. Safety qua structure** | Safety Harness (type system), AutoHarness (action validation) — an toàn từ cấu trúc, không phụ thuộc model alignment | Safety Harness, AutoHarness |
| **6. Model-Harness Co-Training** | Train model *bên trong* harness  → self-summarization outperform prompt-based compaction; harness = part of training | Composer 2 |
| **7. Agent as Persistent Social Entity** | Harness phải hỗ trợ identity persistence, social collaboration, lifelong evolution — agent ≠ resettable function call | Synergy |
| **8. Harness patterns generalize beyond coding** | Progressive disclosure, hierarchical memory, skills — áp dụng được cho multimodal, không chỉ code | GEMS |
| **9. Observable Emergent Collaboration** | Multi-agent cần graph-based observability (DIG) thay vì hardcoded workflows; observe + heal > prescribe | DIG |
