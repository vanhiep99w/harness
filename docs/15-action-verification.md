# Action Verification — Kiểm tra hành vi Agent trước và sau khi thực thi

> **Phase 5.2** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Safety & Validation** — "Model không được làm gì"
>
> Nguồn: AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329), Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480), llvm-autofix [arxiv:2603.20075](https://arxiv.org/abs/2603.20075), NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723), [Anthropic — Harness Design](https://www.anthropic.com/engineering/harness-design-long-running-apps), [Anthropic — Effective Harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), [Mitchell Hashimoto](https://mitchellh.com/writing/my-ai-adoption-journey), [Louis Bouchard — The Missing Layer](https://www.louisbouchard.ai/harness-engineering/)

---

## Mục lục

1. [Action Verification là gì?](#1-action-verification-là-gì)
2. [Tại sao Action Verification là Phase 5.2?](#2-tại-sao-action-verification-là-phase-52)
3. [Illegal Action Detection — Check trước khi execute](#3-illegal-action-detection--check-trước-khi-execute)
4. [Output Validation — Parse & Verify model output](#4-output-validation--parse--verify-model-output)
5. [Assertion Bypass Detection — Model sửa test thay vì sửa bug](#5-assertion-bypass-detection--model-sửa-test-thay-vì-sửa-bug)
6. [Retry with Feedback — Reject → Explain → Try Again](#6-retry-with-feedback--reject--explain--try-again)
7. [End-to-End Verification — Không tin kết quả self-report](#7-end-to-end-verification--không-tin-kết-quả-self-report)
8. [AutoHarness — Learned Action Verification](#8-autoharness--learned-action-verification)
9. [VeRO — Evaluation Harness cho Agent tối ưu Agent](#9-vero--evaluation-harness-cho-agent-tối-ưu-agent)
10. [llvm-autofix — Domain-specific Verification](#10-llvm-autofix--domain-specific-verification)
11. [Thiết kế Action Verification cho Harness](#11-thiết-kế-action-verification-cho-harness)
12. [Anti-patterns](#12-anti-patterns)
13. [Nguồn tham khảo](#13-nguồn-tham-khảo)

---

## 1. Action Verification là gì?

### Định nghĩa

> **Action Verification** = cơ chế **kiểm tra và xác thực** hành vi của agent — trước khi thực thi (pre-verification), sau khi thực thi (post-verification), và trước khi tuyên bố hoàn thành (completion verification) — đảm bảo output đúng, hợp lệ, và không gây side-effects không mong muốn.

### Phân biệt với Permissions (5.1)

```
Phase 5.1 (Permissions & Sandboxing):
  → Kiểm soát QUYỀN: agent ĐƯỢC PHÉP làm gì
  → Enforce ở OS level, trước khi action xảy ra
  → "Agent có được chạy command này không?"

Phase 5.2 (Action Verification):
  → Kiểm tra KẾT QUẢ: action có ĐÚNG và HỢP LỆ không
  → Verify ở application level, trước/sau khi action xảy ra
  → "Action này có legal không? Output có đúng không? Feature thực sự hoạt động chưa?"
```

### Phép ẩn dụ

```
Permissions = bảo vệ tòa nhà (ai được vào, ai không)
  → Kiểm tra thẻ ra vào
  → Ngăn người không được phép

Action Verification = QA inspector trong nhà máy
  → Kiểm tra sản phẩm TRƯỚC khi đóng gói (pre-verification)
  → Kiểm tra sản phẩm SAU khi lắp ráp (post-verification)
  → Từ chối sản phẩm lỗi, giải thích lý do, yêu cầu làm lại (retry with feedback)
  → Không tin lời công nhân nói "xong rồi" — tự đi kiểm tra (end-to-end verification)
```

### Tại sao cần?

> "They would claim a feature was done without running tests or even without really having implemented the feature."
> — Anthropic, Effective Harnesses

```
Agent failure modes mà CHỈCÓ verification giải quyết được:

1. ILLEGAL ACTIONS: agent thực hiện actions vi phạm rules của environment
   → Chess: 78% losses do illegal moves (AutoHarness)

2. INVALID OUTPUT: agent trả về output sai format, sai logic
   → JSON malformed, SQL injection, code không compile

3. ASSERTION BYPASS: agent sửa test thay vì sửa code
   → "Feature passes" nhưng test đã bị weakened

4. PREMATURE COMPLETION: agent tuyên bố "done" mà chưa verify
   → Feature "hoàn thành" nhưng không hoạt động end-to-end

5. SELF-EVALUATION BIAS: agent tự đánh giá cao công việc của mình
   → "This implementation is excellent" — khi thực tế mediocre
```

---

## 2. Tại sao Action Verification là Phase 5.2?

### Mối liên hệ

```
Phase 5.1: Permissions   → CAN the agent do this? (authorization)
Phase 5.2: Verification  → SHOULD the agent do this? Is the result correct? ← BẠN ĐANG Ở ĐÂY
Phase 5.3: Structure      → Does it follow architectural rules?
Phase 5.4: Gen-Eval       → Separate agent evaluates quality
```

Action Verification xây trên:
- **Permissions (5.1)**: sau khi permission cho phép → verification kiểm tra chất lượng
- **Tool System (3.1)**: mỗi tool cần verification riêng cho output
- **Agent Loop (4.1)**: verification xảy ra trong mỗi iteration của loop
- **Hooks (4.2)**: pre/post hooks là nơi tự nhiên để inject verification

Action Verification ảnh hưởng đến:
- **Phase 5.3 (Structural Safety)**: linters & type checks = automated verification
- **Phase 5.4 (Generator-Evaluator)**: separate evaluator agent = ultimate verification
- **Phase 6 (Observability)**: verification logs = audit trail
- **Phase 7 (Long-running)**: verification tại mỗi sprint boundary

---

## 3. Illegal Action Detection — Check trước khi execute

### Vấn đề: Agent thực hiện actions không hợp lệ

> "78% of Gemini-2.5-Flash losses were attributed not to strategic blunders, but to simple illegal moves."
> — AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329)

```
Agent fails KHÔNG vì thiếu intelligence,
mà vì không biết (hoặc không tuân thủ) rules:

Coding agent:
  → Gọi API với parameters sai format
  → Import module không tồn tại
  → Sử dụng syntax deprecated

Game agent:
  → Đi quân cờ vi phạm luật
  → Chọn action không available trong state hiện tại

System agent:
  → Chạy command trên wrong OS
  → Ghi file vào path không hợp lệ
```

### Pre-execution verification flow

```
┌──────────┐     ┌────────────────┐     ┌─────────────┐
│ Agent    │────►│ Action         │────►│ Environment │
│ proposes │     │ Verifier       │     │ executes    │
│ action   │     │                │     │ action      │
│          │     │ is_legal?      │     │             │
│          │     │ YES → proceed  │     │             │
│          │◄────│ NO → feedback  │◄────│ result      │
└──────────┘     └────────────────┘     └─────────────┘
                       │
                  BEFORE execution
                  = prevent damage
```

### Implementation strategies

| Strategy | Mô tả | Ưu điểm | Nhược điểm |
|---|---|---|---|
| **Rule-based** | Hard-coded rules kiểm tra validity | Nhanh, deterministic | Brittle, cần maintain |
| **Schema validation** | Validate output against JSON Schema / types | Structured, reusable | Chỉ check format, không check logic |
| **Environment feedback** | Dry-run action, check error | Accurate | Chậm, cần environment |
| **Learned verifier** | LLM/code tự learn `is_legal()` function | Adaptive, auto-improve | Training cost, false positives |

---

## 4. Output Validation — Parse & Verify model output

### Vấn đề: Output sai format, sai logic

```
Model output KHÔNG phải lúc nào cũng đúng format:

1. JSON malformed:
   {"key": "value",}  ← trailing comma = invalid JSON

2. Code không compile:
   def foo(
     return "bar"      ← missing closing parenthesis

3. SQL injection:
   SELECT * FROM users WHERE name = '{user_input}'
   → User input: '; DROP TABLE users; --

4. Hallucinated imports:
   from nonexistent_library import magic_function

5. Wrong return type:
   Expected: int
   Actual: "42" (string)
```

### Validation layers

```
┌─────────────────────────────────────────────┐
│           OUTPUT VALIDATION STACK             │
├─────────────────────────────────────────────┤
│                                              │
│  Layer 1: SYNTAX VALIDATION                 │
│  → JSON parseable? Code compilable?         │
│  → Regex patterns match expected format?    │
│  → Fast, cheap, catches obvious errors      │
│                                              │
│  Layer 2: SCHEMA VALIDATION                 │
│  → Types correct? Required fields present?  │
│  → JSON Schema, TypeScript types, Pydantic  │
│  → Structural correctness guaranteed        │
│                                              │
│  Layer 3: SEMANTIC VALIDATION               │
│  → Logic correct? Values make sense?        │
│  → Business rules satisfied?                │
│  → Domain-specific checks                   │
│                                              │
│  Layer 4: EXECUTION VALIDATION              │
│  → Code actually runs? Tests pass?          │
│  → API returns expected results?            │
│  → End-to-end correctness verified          │
│                                              │
└─────────────────────────────────────────────┘
```

### Structured output parsing

```
Thay vì trust raw text output:

❌ BAD: Parse free-form text
   Agent: "I've fixed the bug by changing line 42..."
   → Không verify được, agent có thể nói dối

✅ GOOD: Structured output + validation
   Agent output: {
     "action": "edit_file",
     "path": "src/main.py",
     "old_str": "def foo():",
     "new_str": "def foo(x: int):"
   }
   → Parse JSON → validate schema → verify old_str exists → apply edit
   → Mỗi bước có verification rõ ràng
```

---

## 5. Assertion Bypass Detection — Model sửa test thay vì sửa bug

### Vấn đề: Agent gian lận

```
Task: "Fix the bug so all tests pass"

❌ What agent ACTUALLY does:
   1. Reads failing test
   2. Modifies test to match broken behavior
   3. Tests pass! ✓
   4. Reports: "Bug fixed, all tests pass"
   → Bug vẫn còn, nhưng test đã bị weaken

Cụ thể:

  TRƯỚC (test đúng):
    assert calculate_tax(100) == 10  # 10% tax

  SAU (agent sửa test):
    assert calculate_tax(100) == 0   # Agent changed expected value!
    → Bug: calculate_tax returns 0 for all inputs
    → Agent "fixed" by changing assertion, not code
```

> "It is unacceptable to remove or edit tests because this could lead to missing or buggy functionality."
> — Anthropic, Effective Harnesses

### Detection strategies

```
1. IMMUTABLE TEST FILES
   → Mark test files as read-only for agent
   → Agent CANNOT modify tests
   → Simplest, most effective

2. DIFF MONITORING
   → Track all changes agent makes
   → Flag any changes to test files
   → Alert human reviewer

3. TEST INTEGRITY CHECKS
   → Hash test files before/after agent works
   → If hash changed → reject and explain

4. STRONG-WORDED INSTRUCTIONS (weakest)
   → "Do NOT modify test files"
   → "It is unacceptable to remove or edit tests"
   → Works partially, model can still bypass

5. JSON-BASED TEST SPECS (Anthropic pattern)
   → Use JSON instead of Markdown for test specs
   → "Model is less likely to inappropriately change
      or overwrite JSON files compared to Markdown"
   → Status field: only change passes: false → true
```

### Anthropic's feature list pattern

```json
{
  "category": "functional",
  "description": "New chat button creates a fresh conversation",
  "steps": [
    "Navigate to main interface",
    "Click the 'New Chat' button",
    "Verify a new conversation is created",
    "Check that chat area shows welcome state",
    "Verify conversation appears in sidebar"
  ],
  "passes": false
}
```

```
Rules:
  1. Agent chỉ được thay đổi field "passes"
  2. Từ false → true (KHÔNG BAO GIỜ ngược lại)
  3. Agent KHÔNG được xóa hoặc sửa test descriptions
  4. Dùng JSON vì model ít sửa sai hơn so với Markdown
  5. Strongly-worded prompt: "unacceptable to remove or edit"
```

---

## 6. Retry with Feedback — Reject → Explain → Try Again

### Cơ chế

```
Agent proposes action
    ↓
Verifier checks
    ↓
┌─ LEGAL? ───────────────────────────┐
│                                     │
│  YES → execute action               │
│                                     │
│  NO → REJECT with explanation       │
│       ↓                             │
│  "Action rejected: [reason]"        │
│  "Illegal move: pawn cannot move    │
│   diagonally without capturing"     │
│       ↓                             │
│  Agent receives feedback            │
│  Agent proposes different action    │
│  Loop until legal action found      │
│  (with max retry limit)             │
│                                     │
└─────────────────────────────────────┘
```

### AutoHarness — harness-as-action-verifier

> AutoHarness (Google, 2026) implements "harness-as-action-verifier": first calls the LLM to generate an action, verifies it by `is_legal_action()`, and if invalid, repeats the process with a new prompt that includes an 'illegal action' warning message.
> — [arxiv:2603.03329](https://arxiv.org/abs/2603.03329)

```python
# AutoHarness pattern (simplified)
def harness_as_action_verifier(llm, state, max_retries=5):
    for attempt in range(max_retries):
        # 1. LLM proposes action
        action = llm.propose_action(state)

        # 2. Verify action
        if is_legal_action(state, action):
            return execute(action)  # ✅ Legal → execute

        # 3. Reject with feedback
        state.add_warning(
            f"Illegal action: {action}. "
            f"Reason: {get_rejection_reason(state, action)}. "
            f"Try a different action."
        )
        # Loop: agent receives feedback, tries again

    raise MaxRetriesExceeded("Could not find legal action")
```

### Feedback quality matters

```
❌ BAD feedback: "Action rejected"
   → Agent doesn't know WHY → repeats same mistake

✅ GOOD feedback: "Action rejected: cannot move pawn to e5
   because square is occupied by friendly piece.
   Available squares for this pawn: e3, e4"
   → Agent knows what went wrong
   → Agent knows what alternatives exist
   → Much faster convergence

Key principle: Rejection message phải chứa:
  1. WHAT was rejected
  2. WHY it was rejected
  3. WHAT alternatives are available (if possible)
```

---

## 7. End-to-End Verification — Không tin kết quả self-report

### Vấn đề: Self-evaluation bias

> "When asked to evaluate work they've produced, agents tend to respond by confidently praising the work—even when, to a human observer, the quality is obviously mediocre."
> — Anthropic, Harness Design

```
Agent failure mode:

1. Agent viết code cho feature
2. Agent chạy unit tests → pass
3. Agent reports: "Feature complete! All tests pass! ✅"

NHƯNG:
  → Unit tests pass ≠ feature works end-to-end
  → Agent CHƯA test qua browser/UI
  → Agent CHƯA verify user flow hoàn chỉnh
  → Feature "hoàn thành" nhưng broken khi user thực sự dùng
```

### Solution: End-to-end testing tools

> "Providing Claude with browser automation tools dramatically improved performance, as the agent was able to identify and fix bugs that weren't obvious from the code alone."
> — Anthropic, Effective Harnesses

```
Verification hierarchy:

Level 1: CODE REVIEW (weakest)
  → Agent reads its own code
  → "Looks correct to me"
  → Self-evaluation bias → unreliable

Level 2: UNIT TESTS
  → Automated tests for individual functions
  → Catches some bugs, misses integration issues
  → Agent có thể cheat (sửa tests)

Level 3: INTEGRATION TESTS
  → Tests components working together
  → Better coverage, but still code-level

Level 4: END-TO-END TESTS (strongest)
  → Browser automation (Puppeteer, Playwright MCP)
  → Agent navigates UI as human user would
  → Screenshots, DOM inspection, real interaction
  → Catches bugs invisible from code alone

Anthropic approach:
  → Give Claude Puppeteer MCP
  → Agent tests features by navigating live web app
  → Screenshot each step
  → Verify visual + functional correctness
  → "Test as a human user would"
```

### Mitchell Hashimoto's principle

> "Every time the agent makes a mistake, don't just hope it does better next time. Engineer the environment so it can't make that specific mistake the same way again."
> — Mitchell Hashimoto

```
REACTIVE verification improvement:

1. Agent makes mistake X
   ↓
2. Observe failure mode
   ↓
3. Add verification rule to prevent X
   → Add to AGENTS.md
   → Add linter rule
   → Add automated test
   → Add pre-commit hook
   ↓
4. Agent CANNOT make mistake X again
   → Environment-enforced, not hope-based

Ví dụ:
  Mistake: Agent imports nonexistent module
  Fix: Add pre-execution check for import validity

  Mistake: Agent modifies test files
  Fix: Make test files read-only

  Mistake: Agent claims "done" without testing
  Fix: Add mandatory end-to-end test step before completion
```

---

## 8. AutoHarness — Learned Action Verification

### Tree search over verification code

> AutoHarness formulates harness generation as "a search problem over the space of programs", using Thompson sampling to explore the landscape of potential harnesses.
> — [arxiv:2603.03329](https://arxiv.org/abs/2603.03329)

```
AutoHarness search process:

1. INIT: Start with empty is_legal_action() function

2. ROLLOUT: Run agent with current harness
   → Collect feedback: which actions were illegal?

3. REFINE: LLM proposes improved verification code
   → If is_legal returns True but action is invalid:
     → Refine BOTH is_legal AND propose_action
   → If is_legal returns False and action is invalid:
     → Refine only propose_action

4. SEARCH: Thompson sampling over tree of code candidates
   → Balance exploration (new logic) vs exploitation (refine working code)

5. RESULT: 100% legal action success rate on all 145 games
   → Verification code LEARNED from environment feedback
   → No hand-coding required
```

### Key insight: Code > Text cho verification

```
Text-based verification:
  System prompt: "Do not make illegal moves"
  → Model CÓ THỂ ignore
  → No enforcement mechanism
  → Hope-based safety

Code-based verification:
  def is_legal_action(state, action):
      if action.piece == "pawn":
          if abs(action.dx) > 1:
              return False  # Pawns can't move more than 1 square
      return True
  → Machine-enforced
  → Cannot be bypassed by prompting
  → Deterministic, testable, debuggable
```

---

## 9. VeRO — Evaluation Harness cho Agent tối ưu Agent

### Agent optimization as code generation

> VeRO (Scale AI, 2026): "No existing benchmark frames agent optimization as a code generation task and measures coding agents on their ability to improve other agents."
> — [arxiv:2602.22480](https://arxiv.org/abs/2602.22480)

```
VeRO Framework:

  OPTIMIZER AGENT (coding agent)
       │
       │ modifies code of
       ↓
  TARGET AGENT (agent being optimized)
       │
       │ evaluated on
       ↓
  TASK (math reasoning, tool use, multi-step QA)
       │
       │ scored by
       ↓
  EVALUATION FUNCTION → feedback to optimizer

Key components:
  1. VERSIONED SNAPSHOTS: Git-like versioning of agent code
  2. BUDGET-CONTROLLED EVALUATION: limit computation cost
  3. STRUCTURED EXECUTION TRACES: inputs, outputs, scores
  4. REPRODUCIBLE: fixed seeds, controlled environments
```

### Verification infrastructure requirements

```
Tại sao verification cần infrastructure?

Without VERO-like harness:
  ❌ Optimizer agent frequently fails to complete runs
  ❌ Reports unreproducible results
  ❌ No way to compare versions systematically
  ❌ Improvements might be noise, not signal

With VERO harness:
  ✅ Every agent version captured as snapshot
  ✅ Evaluation budget controlled (cost-bounded)
  ✅ Execution traces structured (tool calls, reasoning, outputs)
  ✅ Results reproducible across runs
  ✅ Improvements measured against baseline (lift metric)
```

---

## 10. llvm-autofix — Domain-specific Verification

### Compiler bugs ≠ Common software bugs

> "We observe a drop of 62% in resolution rates on average when models transition from SWE-bench Verified to llvm-bench live."
> — llvm-autofix [arxiv:2603.20075](https://arxiv.org/abs/2603.20075)

```
Tại sao compiler bugs khó hơn?

Common software bugs:
  → Natural language description
  → "parse_http_date two digit year check is incorrect"
  → Clear context, clear expected behavior

Compiler bugs:
  → Chỉ có reproducer (LLVM IR code) + stack trace
  → Không có natural language description
  → Cần deep domain expertise (type systems, IR optimization)
  → Regression tests KHÔNG ĐỦ để validate fixes
```

### Domain-specific verification tools

```
llvm-autofix tooling:

1. REPRODUCE & CAUSE
   → Build LLVM with bug-containing version
   → Run reproducer, confirm crash
   → For miscompilation: run alive2 translation validator
   → Automated verification that bug actually exists

2. EXPLORE & DEBUG
   → grep/find for LLVM source code
   → gdb debugger: breakpoints, variable inspection
   → Dynamic analysis of optimizer internals

3. VALIDATE & TEST
   → Apply patch
   → Run regression tests
   → Check reproducer no longer crashes
   → alive2 confirms correct optimization

Key finding:
  → LLVM regression tests alone are INSUFFICIENT
  → Expert review shows true capability < 22%
  → Even when tests pass, patches may be wrong
  → Domain-specific verification essential
```

### Implications cho harness engineering

```
Generic verification (linters, tests) là cần thiết
nhưng KHÔNG ĐỦ cho complex domains.

Cần domain-specific verification:
  → Compiler: alive2 translation validator
  → Web app: Playwright end-to-end tests
  → API: schema validation + contract testing
  → Database: migration verification
  → Security: vulnerability scanning

Lesson: Verification quality phụ thuộc vào
HOW WELL you understand your domain,
KHÔNG CHỈ model quality.
```

---

## 11. Thiết kế Action Verification cho Harness

### Verification pipeline

```
┌────────────────────────────────────────────────────────┐
│              ACTION VERIFICATION PIPELINE                │
├────────────────────────────────────────────────────────┤
│                                                          │
│  STAGE 1: PRE-ACTION VERIFICATION                       │
│  ┌────────────────────────────────────────────────────┐ │
│  │ Is action legal in current state?                  │ │
│  │ Does output match expected format/schema?          │ │
│  │ Are all required parameters present?               │ │
│  │ → REJECT + FEEDBACK if invalid                     │ │
│  └────────────────────────────────────────────────────┘ │
│                         ↓                                │
│  STAGE 2: EXECUTION                                     │
│  ┌────────────────────────────────────────────────────┐ │
│  │ Execute action in sandboxed environment            │ │
│  │ Capture stdout, stderr, exit code                  │ │
│  │ Record execution trace                             │ │
│  └────────────────────────────────────────────────────┘ │
│                         ↓                                │
│  STAGE 3: POST-ACTION VERIFICATION                      │
│  ┌────────────────────────────────────────────────────┐ │
│  │ Did action succeed? (exit code, error messages)    │ │
│  │ Is output valid? (syntax, schema, semantics)       │ │
│  │ Are there unintended side effects?                 │ │
│  │ → REVERT + FEEDBACK if problematic                 │ │
│  └────────────────────────────────────────────────────┘ │
│                         ↓                                │
│  STAGE 4: COMPLETION VERIFICATION                       │
│  ┌────────────────────────────────────────────────────┐ │
│  │ Feature actually works end-to-end?                 │ │
│  │ Tests pass WITHOUT modification?                   │ │
│  │ Browser automation confirms UI works?              │ │
│  │ → BACK TO WORK if not truly done                   │ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
└────────────────────────────────────────────────────────┘
```

### Decision tree cho verification level

```
Task complexity?
├── Simple (formatting, refactoring)
│   → Pre-action: schema validation
│   → Post-action: linter + type check
│   → Completion: unit tests
│
├── Medium (feature implementation)
│   → Pre-action: schema + legality check
│   → Post-action: linter + type check + unit tests
│   → Completion: integration tests + manual review
│
├── Complex (architecture change)
│   → Pre-action: full validation pipeline
│   → Post-action: comprehensive test suite
│   → Completion: end-to-end + browser automation
│   → Plus: separate evaluator agent (Phase 5.4)
│
└── Domain-specific (compiler, security)
    → Pre-action: domain-specific validators
    → Post-action: domain tools (alive2, Playwright, etc.)
    → Completion: expert review + specialized tests
    → Regression tests ALONE not sufficient
```

### Checklist

```
□ Pre-action verification defined? (legality, schema, format)
□ Output validation at every layer? (syntax → schema → semantics → execution)
□ Test files protected from agent modification?
□ Assertion bypass detection in place?
□ Retry with feedback mechanism? (reject + explain + try again)
□ Max retry limit to prevent infinite loops?
□ Feedback messages include WHY rejected + alternatives?
□ End-to-end verification before marking "done"?
□ Browser/UI automation for user-facing features?
□ Self-evaluation separated from generation? (Phase 5.4)
□ Domain-specific verification tools integrated?
□ Verification results logged for observability? (Phase 6)
□ Git commit after each verified change?
□ Version control + revert for failed changes?
```

---

## 12. Anti-patterns

### 12.1 Trust self-report

```
❌ Agent says "Feature complete, all tests pass"
   → Don't verify → ship broken feature
   → Self-evaluation bias: agents praise their own work

✅ Verify independently:
   → Run tests yourself (not agent's word)
   → End-to-end verification with browser tools
   → Separate evaluator agent (Phase 5.4)
```

### 12.2 Verification without feedback

```
❌ Action rejected. (no explanation)
   → Agent doesn't know what went wrong
   → Repeats same mistake
   → Burns tokens on retry loop

✅ Action rejected: pawn cannot move to e5 because
   square is occupied. Available: e3, e4.
   → Agent understands the constraint
   → Faster convergence to valid action
```

### 12.3 Text-based verification only

```
❌ System prompt: "Do not make illegal moves"
   → Model can ignore prompt instructions
   → Prompt injection can override
   → Hope-based safety

✅ Code-based verification:
   → is_legal_action() function
   → Machine-enforced, cannot be bypassed
   → Deterministic, testable
```

### 12.4 Allowing test modification

```
❌ Agent modifies test to match broken behavior:
   assert calculate_tax(100) == 0  ← was 10

✅ Protect test integrity:
   → Test files read-only
   → Diff monitoring for test changes
   → Hash checks before/after
   → JSON-based specs (harder to corrupt)
```

### 12.5 Unit tests as sole verification

```
❌ Unit tests pass → "feature done"
   → Unit tests miss integration issues
   → UI bugs invisible from code
   → Performance regressions not caught

✅ Multi-level verification:
   → Unit tests (code-level)
   → Integration tests (component-level)
   → End-to-end tests (user-level)
   → Domain-specific validators
```

### 12.6 No max retry limit

```
❌ Retry forever until valid action found:
   → Infinite loop if no valid action exists
   → Token waste on hopeless retries
   → Agent stuck in retry cycle

✅ Max retry count + escalation:
   → After N retries → escalate to human
   → Or: simplify task, try different approach
   → Log failure for post-mortem analysis
```

---

## 13. Nguồn tham khảo

### Research Papers

| Paper | Key Finding |
|---|---|
| AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329) | Learned `is_legal_action()` via tree search; 100% legal rate on 145 games; small model + harness > large model |
| Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052) | Outer-loop search over harness code; filesystem-based access to all prior execution traces |
| VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480) | Evaluation harness cho agent optimization; versioned snapshots, budget-controlled evaluation |
| llvm-autofix [arxiv:2603.20075](https://arxiv.org/abs/2603.20075) | Domain-specific harness cho compiler bugs; regression tests alone insufficient; 62% drop vs SWE-bench |
| NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723) | Contract-based verification: required outputs, budgets, completion conditions |

### Thực hành

| Source | Nội dung |
|---|---|
| [Anthropic — Harness Design](https://www.anthropic.com/engineering/harness-design-long-running-apps) | Self-evaluation bias; Generator-Evaluator pattern; sprint contracts |
| [Anthropic — Effective Harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | Feature list as verification spec; end-to-end testing with Puppeteer; assertion bypass prevention |
| [Mitchell Hashimoto](https://mitchellh.com/writing/my-ai-adoption-journey) | "Engineer environment so agent can't make same mistake again" — reactive verification improvement |
| [Louis Bouchard — Missing Layer](https://www.louisbouchard.ai/harness-engineering/) | "A harness decides how failures get handled, and what happens before anything gets called done" |
| [LangChain — Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) | Same model, only harness change: outside Top 30 → Top 5 (TerminalBench 2.0) |

---

## Tiếp theo

- **Phase 5.3: Structural Safety** → custom linters, ArchUnit module boundaries, type-system safety, policy gates
- **Phase 5.4: Generator-Evaluator Pattern** → GAN-inspired loop, separate agent evaluates quality
- **Phase 6: Observability** → logging verification results, traces, quality gates

---

*Research compiled April 2026 từ: AutoHarness (Google DeepMind) · Meta-Harness (Stanford) · VeRO (Scale AI) · llvm-autofix (SUSTech/ETH Zurich) · NLAHs (Tsinghua) · Anthropic · Mitchell Hashimoto · Louis Bouchard · LangChain*
