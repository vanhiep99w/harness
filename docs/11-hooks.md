# Hooks — Deterministic Logic Trong Vòng Lặp Probabilistic

> **Phase 4.2** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Control Flow** — inject code chắc chắn vào agent loop
>
> Nguồn: NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723), Safety Harness [arxiv:2603.00991](https://arxiv.org/abs/2603.00991), AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329), VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480), llvm-autofix [arxiv:2603.20075](https://arxiv.org/abs/2603.20075), Anthropic Claude Code, [HumanLayer — Skill Issue](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents)

---

## Mục lục

1. [Hooks là gì?](#1-hooks-là-gì)
2. [Tại sao Hooks là Phase 4.2?](#2-tại-sao-hooks-là-phase-42)
3. [Hook Types — 4 loại hooks](#3-hook-types--4-loại-hooks)
4. [Exit Codes — Ngôn ngữ giao tiếp của Hooks](#4-exit-codes--ngôn-ngữ-giao-tiếp-của-hooks)
5. [Claude Code Hooks — Implementation thực tế](#5-claude-code-hooks--implementation-thực-tế)
6. [NLAHs: Adapters & Scripts — Hooks trong Natural Language Harness](#6-nlahs-adapters--scripts--hooks-trong-natural-language-harness)
7. [Hooks cho Safety — Từ AutoHarness đến Type-System](#7-hooks-cho-safety--từ-autoharness-đến-type-system)
8. [Hooks cho Observability — VeRO & Auto-commit](#8-hooks-cho-observability--vero--auto-commit)
9. [Hooks cho Validation — llvm-autofix Pattern](#9-hooks-cho-validation--llvm-autofix-pattern)
10. [Thiết kế Hook System cho Harness](#10-thiết-kế-hook-system-cho-harness)
11. [Anti-patterns](#11-anti-patterns)
12. [Nguồn tham khảo](#12-nguồn-tham-khảo)

---

## 1. Hooks là gì?

### Định nghĩa

> **Hooks** = **deterministic code** chạy tại các lifecycle events trong agent loop. Khác với model (probabilistic — có thể ignore instructions), hooks là **guaranteed** — chạy đúng thời điểm, đúng logic, không bị model bỏ qua.

### Insight cốt lõi

```
LLM Agent = Probabilistic (model có thể làm bất kỳ thứ gì)
Hooks     = Deterministic  (code CHẮC CHẮN chạy đúng logic)

Hook = inject deterministic logic vào vòng lặp probabilistic
→ Đảm bảo những thứ model KHÔNG ĐƯỢC PHÉP bỏ qua
```

### Phép ẩn dụ

```
Agent KHÔNG CÓ hooks = lái xe không có guardrails
  → Tài xế (model) tự quyết mọi thứ
  → Có thể chạy sai làn, vượt tốc độ, đâm vào vách núi
  → Không ai kiểm tra → tai nạn xảy ra

Agent CÓ hooks = lái xe có guardrails + trạm kiểm soát
  → Trước khi qua ngã tư (pre-tool): kiểm tra đèn đỏ
  → Sau khi qua ngã tư (post-tool): kiểm tra có vi phạm không
  → Trước khi về đích (pre-commit): kiểm tra xe còn nguyên vẹn
  → Tài xế vẫn lái, nhưng LUÔN bị kiểm soát ở các điểm quan trọng
```

### Vị trí trong Agent Loop

```
                    [Agent Loop]
                         │
     ┌───────────────────┼───────────────────┐
     │                   │                   │
[Pre-tool Hook]     [Tool runs]        [Post-tool Hook]
  Runs BEFORE           │              Runs AFTER
  tool execution    (actual            tool execution
  → validate        execution)        → format, log,
  → block                              validate output
  → inject context
                                            │
                                   [Pre-commit Hook]
                                     Runs BEFORE
                                     agent completes
                                     → lint, test, verify
                                            │
                                     [Stop Hook]
                                     Runs WHEN
                                     agent is done
                                     → notify, report
```

---

## 2. Tại sao Hooks là Phase 4.2?

### Mối liên hệ

```
Phase 4.1: Agent Loop → VÒNG LẶP cơ bản (reason → act → observe)
Phase 4.2: Hooks      → INJECT deterministic logic vào vòng lặp ← BẠN ĐANG Ở ĐÂY
Phase 4.3: Skills     → EXTEND capabilities theo modules
Phase 4.4: Multi-Agent → SCALE qua nhiều agents
```

Hooks dựa trên Agent Loop (4.1):
- Hooks chạy tại lifecycle events CỦA loop (pre-tool, post-tool, stop)
- Không có loop → không có events → không có hooks

Hooks là bridge tới:
- Phase 5 (Safety): Pre-tool hooks = permission gates, action verification
- Phase 6 (Observability): Post-tool hooks = logging, tracing
- Phase 7 (Long-running): Pre-commit hooks = quality gates trước khi finalize

### Tại sao không gộp vào Agent Loop?

```
Agent Loop = FLOW CONTROL (khi nào chạy, bao nhiêu lần)
Hooks      = SIDE EFFECTS (chạy GÌ tại mỗi event)

Tách biệt → thay đổi hooks KHÔNG ảnh hưởng loop logic
           → thay đổi loop KHÔNG ảnh hưởng hook behavior
           → Composable: mix & match hooks cho từng project
```

---

## 3. Hook Types — 4 loại hooks

### 3.1 Pre-tool Hooks

**Chạy TRƯỚC khi tool execute.** Mục đích: validate, block, inject context.

```bash
# security-check.sh — kiểm tra command nguy hiểm
#!/bin/bash
COMMAND=$(echo "$CLAUDE_TOOL_INPUT" | jq -r '.command')

# Block dangerous commands
if echo "$COMMAND" | grep -qE "rm -rf|DROP TABLE|format C:"; then
    echo "BLOCKED: Dangerous command detected: $COMMAND" >&2
    exit 2  # block + re-engage agent
fi

exit 0  # allow
```

| Use Case | Ví dụ |
|---|---|
| Security scanning | Block `rm -rf`, `DROP TABLE` |
| Permission check | Prevent write to `/etc/`, `.env` |
| Rate limiting | Block nếu > 10 API calls/minute |
| Input sanitization | Strip potential injection từ tool params |
| Cost guard | Block nếu đã vượt token budget |

### 3.2 Post-tool Hooks

**Chạy SAU khi tool execute.** Mục đích: format, log, validate output.

```bash
# lint-after-edit.sh — auto-lint sau mỗi file edit
#!/bin/bash
FILE=$(echo "$CLAUDE_TOOL_RESULT" | jq -r '.path // empty')

if [[ -n "$FILE" && "$FILE" == *.py ]]; then
    python -m black "$FILE" --quiet
    python -m isort "$FILE" --quiet
fi

exit 0  # silent success
```

| Use Case | Ví dụ |
|---|---|
| Auto-format | Black, Prettier, gofmt sau mỗi edit |
| Audit logging | Ghi lại mọi bash command đã chạy |
| Output validation | Kiểm tra tool result có đúng schema |
| Auto-commit | Commit mỗi change nhỏ (VeRO pattern) |
| Metrics | Đếm tokens, time, tool calls |

### 3.3 Pre-commit Hooks

**Chạy trước khi agent kết thúc.** Mục đích: quality gate cuối cùng.

```bash
# pre-commit-check.sh
#!/bin/bash
# Type check
mypy src/ --quiet || { echo "Type errors found" >&2; exit 1; }
# Lint
ruff check src/ --quiet || { echo "Lint errors found" >&2; exit 1; }
# Tests
pytest tests/ -x --quiet || { echo "Tests failed" >&2; exit 1; }

exit 0
```

| Use Case | Ví dụ |
|---|---|
| Type checking | mypy, tsc, flow |
| Linting | eslint, ruff, clippy |
| Test suite | pytest, jest, go test |
| Build verification | `npm run build` không errors |
| Security audit | `npm audit`, `safety check` |

### 3.4 Stop / Notification Hooks

**Chạy khi agent hoàn thành.** Mục đích: notify, cleanup, report.

```bash
# notify-done.sh
#!/bin/bash
# Desktop notification
osascript -e 'display notification "Agent task complete" with title "Claude Code"'

# Cost report
echo "Iterations: $CLAUDE_ITERATIONS, Tokens: $CLAUDE_TOTAL_TOKENS" >> agent-log.txt
```

| Use Case | Ví dụ |
|---|---|
| User notification | Desktop notification, Slack message |
| Cost report | Log tokens, time, API calls |
| Cleanup | Remove temp files, close connections |
| Analytics | Send metrics to dashboard |

---

## 4. Exit Codes — Ngôn ngữ giao tiếp của Hooks

### 3 exit codes

Exit code là cách hook communicate kết quả cho harness:

| Exit Code | Meaning | Effect on Agent |
|---|---|---|
| `0` | **Silent success** | Hook ran OK, agent continues normally, **không thấy output** |
| `1` | **Error** | Hook failed, log error, agent continues |
| `2` | **Block + re-engage** | Hook blocked action, **agent sees error message và phải retry** |

### Exit code 2 — Quan trọng nhất

Exit code 2 **inject error message vào context** — agent biết tại sao bị blocked và tự sửa approach:

```
Agent tries:  bash("rm -rf /")
                    ↓
Pre-tool hook:  security-check.sh
                    ↓
Hook output:  "BLOCKED: Dangerous command detected: rm -rf /"
Exit code:    2
                    ↓
Agent sees:   Error: "BLOCKED: Dangerous command detected: rm -rf /"
Agent reasons: "I can't use rm -rf. Let me use a safer approach..."
Agent retries: bash("rm -r ./build/")  ← targeted, safe
```

### Tại sao exit code design quan trọng?

```
Exit 0 (silent): Agent KHÔNG biết hook chạy → transparent side effects
  → Auto-format code mà agent không aware
  → Log commands mà agent không bị distract
  → KHÔNG thêm noise vào context

Exit 2 (block): Agent BIẾT và phải REACT → feedback loop
  → Agent learns from block message
  → Adjusts approach
  → Giống "rejection sampling" nhưng deterministic
  → Foundation cho Safety (Phase 5)
```

---

## 5. Claude Code Hooks — Implementation thực tế

### Configuration

Claude Code cho phép configure hooks trong `settings.json` hoặc `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "security-check.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "npx eslint --fix $CLAUDE_FILE_PATHS"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "notify-done.sh"
          }
        ]
      }
    ]
  }
}
```

### Anatomy

| Field | Purpose |
|---|---|
| Event type | `PreToolUse`, `PostToolUse`, `Stop` |
| `matcher` | Regex match tool name — `"Bash"`, `"Edit\|Write"`, `".*"` (all) |
| `type` | Luôn `"command"` (chạy shell command) |
| `command` | Shell command to execute |

### Environment Variables

Hooks nhận context qua environment variables:

| Variable | Available in | Content |
|---|---|---|
| `$CLAUDE_TOOL_INPUT` | PreToolUse | JSON tool call params |
| `$CLAUDE_TOOL_RESULT` | PostToolUse | JSON tool result |
| `$CLAUDE_FILE_PATHS` | PostToolUse (Edit/Write) | Space-separated file paths |
| `$CLAUDE_ITERATIONS` | Stop | Total iterations |
| `$CLAUDE_TOTAL_TOKENS` | Stop | Total tokens consumed |

---

## 6. NLAHs: Adapters & Scripts — Hooks trong Natural Language Harness

### Concept

> NLAHs (Tsinghua, 2026) phân biệt rõ: "Natural language does not replace low-level deterministic code. Instead, it carries editable, inspectable **orchestration logic**, while **adapters and scripts** provide **deterministic hooks** (tests, linters, scrapers, verifiers)."
> — [arxiv:2603.25723](https://arxiv.org/abs/2603.25723)

### NLAHs Architecture

```
NLAH (Natural Language Agent Harness)
├── Orchestration logic (natural language — editable)
│   → "First verify, then generate, then test"
│
├── Contracts (formal constraints)
│   → Required inputs/outputs
│   → Validation gates          ← hooks inject here
│   → Permission boundaries     ← hooks inject here
│   → Retry and stop rules
│
├── Adapters & Scripts (deterministic hooks)
│   → Tests: pytest, jest
│   → Verifiers: type checkers
│   → Linters: eslint, ruff
│   → Scrapers: data extraction
│   → Parsers: format validation
│
└── State semantics (what persists)
    → Artifacts, ledgers, child workspaces
```

### Key insight: Contracts + Hooks

NLAHs formalize hooks thành **contracts** — explicit agreements về:
- **Validation gates**: post-tool hooks kiểm tra output format
- **Permission boundaries**: pre-tool hooks kiểm tra quyền
- **Stop rules**: khi nào hook force-stop agent

> "Contracts: required inputs and outputs, format constraints, validation gates, permission boundaries, retry and stop rules."
> — NLAHs, Section 2.3

**Bài học:** Hooks không chỉ là "script chạy lúc nào đó" — chúng là **enforcement mechanism** cho contracts giữa harness và agent.

---

## 7. Hooks cho Safety — Từ AutoHarness đến Type-System

### 7.1 AutoHarness: Learned Validation Hooks

> AutoHarness (Google, 2026) dùng **LLM sinh code** cho validation hook `is_legal_action()`. Hook này check **trước khi** action execute — chính xác là pre-tool hook pattern.
> — [arxiv:2603.03329](https://arxiv.org/abs/2603.03329)

```python
# AutoHarness: generated pre-tool hook
def is_legal_action(state: GameState, action: str) -> bool:
    """Learned validation — generated by LLM, refined by tree search"""
    if action not in get_valid_moves(state):
        return False
    if violates_game_rules(state, action):
        return False
    return True
```

**Khác biệt với traditional hooks:** Criteria được **learned** (LLM sinh + tree search refine), không phải hand-coded. Nhưng execution vẫn **deterministic** — code chạy, không phải LLM reasoning.

### 7.2 Safety Harness: Type-System Hooks

> Safety Harness (EPFL, 2026) đẩy hook concept xa hơn: thay vì runtime hooks (check lúc chạy), dùng **compile-time hooks** (type system check trước khi code chạy). Scala 3 capture checking đảm bảo **statically** rằng agent code không có side effects ngoài ý muốn.
> — [arxiv:2603.00991](https://arxiv.org/abs/2603.00991)

```
Runtime hook (traditional):
  Agent generates action → Hook checks at runtime → Block if illegal
  → CÓ THỂ miss edge cases

Compile-time hook (Safety Harness):
  Agent generates code → Type system checks at compile time → Reject if unsafe
  → GUARANTEED safe (nếu type system đúng)
```

### So sánh 3 levels

| Level | Mechanism | When | Guarantees |
|---|---|---|---|
| **Hand-coded hooks** | grep/regex patterns | Runtime | Pattern-specific |
| **Learned hooks** (AutoHarness) | LLM-generated code | Runtime | Learned from environment |
| **Type-system hooks** (Safety Harness) | Scala 3 capture checking | Compile time | Static guarantees |

---

## 8. Hooks cho Observability — VeRO & Auto-commit

### VeRO: Auto-commit Hook

> VeRO (2026) giới thiệu pattern quan trọng: **auto-commit hook** — mỗi khi agent thay đổi code, post-tool hook tự động commit vào git. Tạo ra **versioned agent snapshots** và **structured execution traces** cho observability.
> — [arxiv:2602.22480](https://arxiv.org/abs/2602.22480)

```bash
# auto-commit.sh — Post-tool hook
#!/bin/bash
# Check if any files changed
if git diff --quiet; then
    exit 0  # no changes, silent
fi

# Auto-commit with metadata
git add -A
git commit -m "agent: step $CLAUDE_ITERATIONS — $(date -Iseconds)" \
    --trailer "agent-iteration=$CLAUDE_ITERATIONS" \
    --trailer "tokens-used=$CLAUDE_TOTAL_TOKENS" \
    --quiet

exit 0
```

### Lợi ích

```
Không có auto-commit hook:
  → Agent chạy 50 iterations
  → Fail ở iteration 45
  → Mất toàn bộ progress — không biết iteration nào tốt nhất
  → Không thể rollback

Có auto-commit hook:
  → 50 commits tự động, mỗi commit = 1 iteration
  → Fail ở iteration 45 → git revert về iteration 44
  → Git log = execution trace
  → Diff giữa iterations = observable changes
```

### Logging Hook

```bash
# log-tool-calls.sh — Post-tool hook cho audit
#!/bin/bash
TIMESTAMP=$(date -Iseconds)
TOOL_NAME=$(echo "$CLAUDE_TOOL_INPUT" | jq -r '.name // "unknown"')

echo "$TIMESTAMP | $TOOL_NAME | exit=$? | tokens=$CLAUDE_TOTAL_TOKENS" >> .agent-audit.log

exit 0
```

---

## 9. Hooks cho Validation — llvm-autofix Pattern

### Domain-specific validation hooks

> llvm-autofix (ETH Zurich, 2026) sử dụng **Test & Validate** tools như post-tool hooks: sau khi agent submit patch, harness rebuild LLVM, chạy regression tests, validate với `alive2`. Feedback trả về cho agent nếu patch fail.
> — [arxiv:2603.20075](https://arxiv.org/abs/2603.20075)

```bash
# validate-patch.sh — Post-tool hook cho compiler patches
#!/bin/bash
PATCH_FILE="$1"

# Rebuild with patch
make -j$(nproc) 2>&1 || { echo "Build failed" >&2; exit 2; }

# Run regression tests
llvm-lit tests/ 2>&1 || { echo "Regression tests failed" >&2; exit 2; }

# Verify with alive2
alive2-check "$PATCH_FILE" 2>&1 || { echo "Alive2 verification failed" >&2; exit 2; }

echo "Patch validated successfully"
exit 0
```

### Pattern tổng quát: Domain Validation Hook

```
Agent edits code → Post-tool hook runs:
  1. Build project     → fail? → exit 2 ("Build failed: ...")
  2. Run linter        → fail? → exit 2 ("Lint errors: ...")
  3. Run tests         → fail? → exit 2 ("Tests failed: ...")
  4. Domain checks     → fail? → exit 2 ("Domain violation: ...")
  5. All pass          → exit 0 (silent success)
```

Mỗi fail → **exit 2** → agent sees error → adjusts and retries.

---

## 10. Thiết kế Hook System cho Harness

### Decision tree

```
Cần gì?
├── Block dangerous actions TRƯỚC khi chạy?
│   → Pre-tool hook + exit code 2
│   → Ví dụ: security-check.sh
│
├── Auto-format/lint SAU khi edit?
│   → Post-tool hook + exit code 0 (silent)
│   → Ví dụ: eslint --fix, black, prettier
│
├── Validate patch/output SAU khi execute?
│   → Post-tool hook + exit code 2 (nếu fail)
│   → Ví dụ: pytest, mypy, build check
│
├── Quality gate TRƯỚC khi agent kết thúc?
│   → Pre-commit hook + exit code 2
│   → Ví dụ: full test suite, type check
│
├── Track changes cho observability?
│   → Post-tool hook + auto-commit
│   → Ví dụ: VeRO pattern
│
└── Notify user khi xong?
    → Stop hook
    → Ví dụ: desktop notification, Slack
```

### Starter hook set cho coding agent

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{"type": "command", "command": ".hooks/security-check.sh"}]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {"type": "command", "command": ".hooks/auto-format.sh"},
          {"type": "command", "command": ".hooks/auto-commit.sh"}
        ]
      },
      {
        "matcher": "Bash",
        "hooks": [{"type": "command", "command": ".hooks/log-command.sh"}]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {"type": "command", "command": ".hooks/run-tests.sh"},
          {"type": "command", "command": ".hooks/notify.sh"}
        ]
      }
    ]
  }
}
```

### Checklist

```
□ Pre-tool hooks cover dangerous operations? (bash, write, delete)
□ Post-tool hooks auto-format edited files?
□ Post-tool hooks log for audit trail?
□ Pre-commit hooks run tests + lint + type check?
□ Stop hooks notify user?
□ Exit code 2 used for blocking (not exit 1)?
□ Hook scripts tested independently (outside agent)?
□ Hooks fast enough? (< 5s mỗi hook — avoid blocking agent)
□ Hooks có access đúng env vars? ($CLAUDE_TOOL_INPUT, etc.)
```

---

## 11. Anti-patterns

### 11.1 No Hooks At All

```
❌ Agent chạy không có bất kỳ hooks nào
   → Không ai kiểm tra commands
   → Không auto-format → inconsistent code
   → Không tests trước completion → ship bugs

✅ Minimum viable hooks:
   Pre-tool (Bash): security check
   Post-tool (Edit): auto-format
   Stop: run tests
```

### 11.2 Slow Hooks

```
❌ Post-tool hook chạy full test suite (5 phút) sau MỖI edit
   → 50 edits × 5 phút = 250 phút waiting
   → Agent bị block, tốn tiền, user frustrated

✅ Post-tool: fast checks only (lint, format — < 5 seconds)
   Pre-commit: full test suite (chạy 1 lần cuối)
```

### 11.3 Exit Code 1 thay vì Exit Code 2

```
❌ Hook phát hiện dangerous command → exit 1
   → Agent chỉ thấy "error" → không biết tại sao
   → Có thể retry cùng command → infinite loop

✅ Hook phát hiện dangerous command → exit 2
   → Agent sees: "BLOCKED: rm -rf detected. Use targeted delete instead."
   → Agent adjusts approach → problem solved
```

### 11.4 Hooks Thay Đổi Agent State Silently

```
❌ Post-tool hook tự sửa code mà agent không biết
   → Agent đọc lại file → confused vì content khác expected
   → Reasoning bị misaligned với reality

✅ Post-tool hook format code → exit 0 (silent OK)
   NHƯNG: nếu hook THAY ĐỔI LOGIC (không chỉ format):
   → exit 2 → "Hook modified file: changed X to Y"
   → Agent biết và adjust
```

### 11.5 Duplicating Model Logic trong Hooks

```
❌ Hook dùng regex phức tạp để "hiểu" code intent
   → Fragile, false positives/negatives
   → Duplicate cái model đã làm tốt hơn

✅ Hook chỉ làm DETERMINISTIC checks:
   → "File path matches /etc/*?" → Yes/No (deterministic)
   → "Code quality OK?" → Lint/test output (deterministic)
   → KHÔNG: "Is this code correct?" → Model's job
```

### 11.6 No Hook Testing

```
❌ Viết hooks nhưng không test independently
   → Hook có bug → agent bị block sai → debug khó

✅ Test hooks như test code:
   → echo '{"command": "ls -la"}' | CLAUDE_TOOL_INPUT=/dev/stdin ./security-check.sh
   → echo '{"command": "rm -rf /"}' | CLAUDE_TOOL_INPUT=/dev/stdin ./security-check.sh
   → Expect: first → exit 0, second → exit 2
```

---

## 12. Nguồn tham khảo

### Research Papers

| Paper | Key Finding |
|---|---|
| NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723) | "Adapters and scripts provide deterministic hooks"; Contracts = validation gates + permission boundaries |
| Safety Harness [arxiv:2603.00991](https://arxiv.org/abs/2603.00991) | Type-system hooks: compile-time guarantees > runtime checks |
| AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329) | Learned validation hooks: LLM-generated `is_legal_action()` |
| VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480) | Auto-commit hooks: versioned snapshots, structured traces |
| llvm-autofix [arxiv:2603.20075](https://arxiv.org/abs/2603.20075) | Domain validation hooks: build → test → verify pipeline |

### Thực hành

| Source | Nội dung |
|---|---|
| [Claude Code Hooks](https://docs.anthropic.com/en/docs/claude-code) | PreToolUse, PostToolUse, Stop; exit codes; env variables |
| [HumanLayer — Skill Issue](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents) | 6 levers including hooks as deterministic control |

---

## Tiếp theo

- **Phase 4.3: Skills** → reusable instruction modules, SKILL.md, on-demand loading
- **Phase 4.4: Multi-Agent** → orchestration, DIG, communication patterns
- **Phase 5: Safety** → hooks as foundation for permissions & verification

---

*Research compiled April 2026 từ: NLAHs (Tsinghua) · Safety Harness (EPFL) · AutoHarness (Google DeepMind) · VeRO · llvm-autofix (ETH Zurich) · Claude Code Documentation (Anthropic) · HumanLayer*
