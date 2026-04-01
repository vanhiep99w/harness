# Structural Safety — Enforce kiến trúc bằng code, không bằng hy vọng

> **Phase 5.3** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Safety & Validation** — "Model không được làm gì"
>
> Nguồn: Safety Harness [arxiv:2603.00991](https://arxiv.org/abs/2603.00991), LLM Readiness Harness [arxiv:2603.27355](https://arxiv.org/abs/2603.27355), Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477), [OpenAI — Harness Engineering](https://openai.com/index/harness-engineering/), [Mitchell Hashimoto](https://mitchellh.com/writing/my-ai-adoption-journey), [Louis Bouchard — The Missing Layer](https://www.louisbouchard.ai/harness-engineering/), [Bitloops — Architectural Constraints for AI Agents](https://bitloops.com/resources/governance/architectural-constraints-for-ai-agents)

---

## Mục lục

1. [Structural Safety là gì?](#1-structural-safety-là-gì)
2. [Tại sao Structural Safety là Phase 5.3?](#2-tại-sao-structural-safety-là-phase-53)
3. [Custom Linters — Enforce Architectural Rules](#3-custom-linters--enforce-architectural-rules)
4. [Structural Tests (ArchUnit) — Module Boundaries & Dependencies](#4-structural-tests-archunit--module-boundaries--dependencies)
5. [Type-system Safety — Capability Tracking (Scala 3)](#5-type-system-safety--capability-tracking-scala-3)
6. [Policy Gates — Hard Constraints, vi phạm = Reject](#6-policy-gates--hard-constraints-vi-phạm--reject)
7. [LLM Readiness Harness — CI/CD Quality Gates](#7-llm-readiness-harness--cicd-quality-gates)
8. [Linting vs Architectural Validation](#8-linting-vs-architectural-validation)
9. [Thiết kế Structural Safety cho Harness](#9-thiết-kế-structural-safety-cho-harness)
10. [Anti-patterns](#10-anti-patterns)
11. [Nguồn tham khảo](#11-nguồn-tham-khảo)

---

## 1. Structural Safety là gì?

### Định nghĩa

> **Structural Safety** = hệ thống các **quy tắc thực thi được** (executable rules) đảm bảo code do agent sinh ra tuân thủ kiến trúc, module boundaries, dependency rules, và security policies — được enforce bằng linters, type systems, structural tests, và policy gates, KHÔNG phải bằng instructions trong prompt.

### Tại sao cần?

> "Your AI agent just generated code that looks syntactically perfect. It compiles. Tests pass. But it's reached directly into your database layer from a controller. Or created a dependency loop between two modules. Or mixed domain logic with infrastructure concerns."
> — Bitloops

```
AI agents tối ưu cho "solve this task", KHÔNG cho "maintain this system":

1. ARCHITECTURAL DECAY IS SILENT
   → Vi phạm layer boundary 1 lần = ok
   → 10 lần = mess
   → 100 lần = architecture is fiction
   → Agent tạo violations AT SCALE

2. AGENTS CÓ NO MENTAL MODEL
   → Human dev biết "presentation layer KHÔNG nên access database"
   → Agent thấy patterns từ training data + context window
   → Agent giải quyết prompt, KHÔNG giải quyết system coherence

3. REFACTORING BECOMES EXPONENTIAL
   → Mixed concerns → 3x harder to refactor
   → Dozens of violations → paying interest on tech debt EVERY DAY
```

### Phép ẩn dụ

```
Permissions (5.1) = bảo vệ (ai được vào)
Verification (5.2) = QA inspector (kiểm tra output)
Structural Safety (5.3) = building code inspector ← BẠN ĐANG Ở ĐÂY
  → Không chỉ kiểm tra "tòa nhà có đứng vững không"
  → Mà kiểm tra "thiết kế có tuân thủ quy chuẩn xây dựng không"
  → Tường chịu lực đúng vị trí? Hệ thống điện đúng tiêu chuẩn?
  → Nếu vi phạm → KHÔNG cho xây tiếp (build fails)
  → Dù tòa nhà "trông đẹp" → vẫn bị reject nếu vi phạm code

Policy Gates (trong 5.3) = luật pháp
  → Hard constraints mà KHÔNG ai có thể override
  → Vi phạm = reject, KHÔNG có ngoại lệ
  → "Tòa nhà KHÔNG được cao quá X tầng trong khu vực này"
```

---

## 2. Tại sao Structural Safety là Phase 5.3?

### Mối liên hệ

```
Phase 5.1: Permissions   → CAN agent do this?
Phase 5.2: Verification  → IS the output correct?
Phase 5.3: Structure      → DOES it follow the rules? ← BẠN ĐANG Ở ĐÂY
Phase 5.4: Gen-Eval       → Separate agent evaluates quality
```

Structural Safety xây trên:
- **Tool System (3.1)**: linters & type checks là tools trong agent pipeline
- **Hooks (4.2)**: pre-commit hooks inject structural checks tự động
- **Permissions (5.1)**: config files protected → agent không sửa lint rules
- **Verification (5.2)**: structural tests = automated verification layer

Structural Safety ảnh hưởng đến:
- **Phase 5.4 (Generator-Evaluator)**: evaluator dùng structural rules để grade
- **Phase 6 (Observability)**: CI gates = quality signals logged & tracked
- **Phase 7 (Long-running)**: structural drift tăng theo thời gian → cần continuous enforcement

---

## 3. Custom Linters — Enforce Architectural Rules

### Constraint không phải philosophy, mà là testable rule

```
Constraint = specific, testable rule about what's allowed

KHÔNG PHẢI: "Keep separation of concerns"
MÀ LÀ: "Code in controllers/ CANNOT import from db/"

KHÔNG PHẢI: "Follow clean architecture"
MÀ LÀ: "All domain events must end with 'Event'.
         All queries must implement IQuery interface."

KHÔNG PHẢI: "Be careful with dependencies"
MÀ LÀ: "Module A cannot depend on Module B
         if Module B depends on Module A" (no circular deps)
```

### Types of architectural constraints

| Constraint | Rule | Ví dụ |
|---|---|---|
| **Layer boundary** | Code ở layer X không import từ layer Y | Controllers không import từ db |
| **Dependency direction** | Chỉ depend xuống, không depend lên | Infrastructure không depend application |
| **Module isolation** | Module A không import từ Module B | Users module không import billing |
| **Naming convention** | Classes phải follow naming pattern | Repository classes kết thúc bằng `Repository` |
| **Circular dependency** | Không cho phép circular deps | A → B → C → A = BLOCKED |
| **Pattern enforcement** | Endpoints phải qua middleware | User-facing endpoints → AuthMiddleware → Handler |
| **Security boundary** | Sensitive ops phải qua audit | Financial ops → AuditLog.record required |

### ESLint custom rules (JavaScript/TypeScript)

```javascript
// .eslintrc.js — Custom rule: controllers không import từ db
module.exports = {
  rules: {
    'no-restricted-imports': ['error', {
      patterns: [{
        group: ['**/db/**'],
        message: 'Controllers cannot import from db layer directly. Use service layer instead.'
      }]
    }]
  }
};

// Kết quả khi agent vi phạm:
// ERROR: 'import UserRepo from "../db/UserRepo"'
// → Controllers cannot import from db layer directly.
//   Use service layer instead.
```

### Tại sao custom linters critical cho AI agents?

```
Human developer:
  → Có mental model của system
  → Biết "presentation layer KHÔNG nên access database"
  → Chủ ý quyết định vi phạm hoặc tuân thủ

AI agent:
  → KHÔNG có mental model
  → Chỉ có training patterns + context window
  → Tối ưu cho "solve prompt", KHÔNG cho "maintain architecture"
  → Vi phạm boundaries AT SCALE vì không "care"

Custom linter:
  → Machine-readable rules
  → Agent CANNOT violate
  → Faster feedback than CI (catch during generation)
  → Specific error messages guide agent to correct approach
```

---

## 4. Structural Tests (ArchUnit) — Module Boundaries & Dependencies

### ArchUnit: Architecture as testable code

```java
// ArchUnit (JVM) — Testable architectural rules

// Rule 1: Controllers KHÔNG depend on DB
classes()
    .that().resideInAPackage("..controllers..")
    .should().notDependOnClassesThat()
    .resideInAPackage("..db..")
    .check(importedClasses);

// Rule 2: No circular dependencies
slices()
    .matching("com.myapp.(*)..")
    .should().beFreeOfCycles()
    .check(importedClasses);

// Rule 3: Repositories must implement interface
classes()
    .that().haveNameMatching(".*Repository")
    .should().implement(Repository.class)
    .check(importedClasses);

// Khi vi phạm → BUILD FAILS
// "Architecture Violation: Class UserController
//  depends on class UserRepository in package db.
//  Presentation layer cannot access data layer directly."
```

### Structural tests vs unit tests

```
Unit tests:
  → Test behavior: "does this function return correct value?"
  → Local scope: one file at a time
  → Focus: correctness

Structural tests:
  → Test architecture: "does this module depend on correct modules?"
  → Global scope: needs to see WHOLE system
  → Focus: maintainability

CẢ HAI cần thiết:
  → Unit tests giữ code correct
  → Structural tests giữ code maintainable
  → Unit tests pass nhưng architecture vi phạm = tech debt tích lũy
```

### Dependency graph analysis

```
Dependency graph analysis:
  → Build map of "what depends on what"
  → Apply rules to that map
  → Catch subtle violations:

     Module A → Module B → Module C → Module A
     (circular dependency — easy to miss in code review)

  → Agent không thể thấy full graph trong context window
  → Structural test CAN see full graph
  → Automated, deterministic, catch EVERY violation
```

---

## 5. Type-system Safety — Capability Tracking (Scala 3)

### Compile-time safety guarantees

> Safety Harness (EPFL, 2026): "We can construct harnesses that combine safety with expressivity through the systematic use of tracked capabilities."
> — [arxiv:2603.00991](https://arxiv.org/abs/2603.00991)

```
Type-system safety = STRONGEST form of structural safety:

  Runtime checks:  catch errors AFTER they happen
  Linters:         catch errors BEFORE commit
  Type system:     catch errors AT COMPILE TIME
                   → IMPOSSIBLE to violate
                   → Zero runtime overhead
                   → Guarantees for ALL possible inputs

tacit framework (EPFL):
  → Agent sends Scala code via MCP tool calls
  → Code validated by Scala 3 compiler with capture checking
  → Only code that passes compilation is executed
  → Capability safety library = gateway for ALL real-world interactions
```

### Safe mode restrictions

```
Scala 3 safe mode — Language subset cho untrusted agent code:

  import language.experimental.safe

  Restrictions:
  (1) No unchecked type casts → cannot "forget" capabilities
  (2) No caps.unsafe module  → cannot bypass safety
  (3) No @unchecked annotations → no escape hatches
  (4) No runtime reflection → cannot discover hidden APIs
  (5) Capture checking + explicit nulls → all capabilities tracked
  (6) Global objects only if safely implemented → no untracked effects

Agent code viết trong safe mode:
  → Compiler REJECT bất kỳ code nào vi phạm
  → Cannot forge capabilities
  → Cannot exfiltrate classified data
  → Cannot bypass type system
  → Guaranteed at COMPILE TIME
```

### Scoped capabilities pattern

```scala
// FileSystem capability — scoped to block
def requestFileSystem[T](root: String)
  (op: FileSystem^ => T)
  (using IOCapability): T

// Agent MUST use within block
requestFileSystem("/data") { fs =>
  val f = fs.access("output.txt")
  f.write("result")
  // fs capability CANNOT escape this block
  // Compiler prevents returning or storing fs
}

// Same pattern for network & process execution
def requestNetwork[T](hosts: Set[String])
  (op: Network^ => T)(using IOCapability): T

def requestExecPermission[T](commands: Set[String])
  (op: ProcessPermission^ ?=> T)(using IOCapability): T

// Key: capabilities are SCOPED, TRACKED, and ENFORCED by compiler
```

---

## 6. Policy Gates — Hard Constraints, vi phạm = Reject

### Policy-as-code

> "Manual policy enforcement doesn't scale. Policy as code solves this by encoding organizational rules into machine-readable, version-controlled code."
> — Platform Engineering

```
Policy-as-code: transform documentation → executable rules

KHÔNG PHẢI: Wiki page "Security Guidelines"
  → Nobody reads, nobody enforces
  → Becomes outdated immediately

MÀ LÀ: policy.yaml + OPA/Kyverno enforcement
  → Machine-readable
  → Version-controlled (Git)
  → Evaluated automatically at deployment time
  → Violations BLOCKED, not just warned
```

### Hard gates vs soft gates

```
SOFT GATE (warning):
  → "Warning: this violates policy X"
  → Developer/agent CAN proceed anyway
  → Good for transitioning, BAD for enforcement

HARD GATE (block):
  → "Blocked: policy violation. Cannot proceed."
  → Developer/agent CANNOT bypass
  → Enterprise denylist = HARD GATE always
  → Critical for security & compliance

Policy compliance as HARD GATE in CI:
  → Runs that violate policies CANNOT pass gates
  → Even if scalar quality score is high
  → Policy violation = immediate reject
  → No amount of "good code" compensates for policy breach
```

### OPA (Open Policy Agent) pattern

```
OPA/Gatekeeper flow:

  1. Developer/agent submits deployment
  2. Admission controller intercepts request
  3. Policy engine evaluates against active policies
  4. PASS → admit resource
     FAIL → reject with detailed error message

Error message MUST be actionable:
  ❌ "Policy violation"
  ✅ "Deployment rejected: image contains CVE-2024-1234.
      Update base image to 2.1.3 or higher."

  ❌ "Architecture violation"
  ✅ "controllers.UserController cannot import db.UserRepository
      because presentation layer cannot access data layer directly.
      Use UserRepository through a service layer (e.g., UserService
      in the application layer)."
```

### Policy types cho AI agents

| Policy Type | Enforcement | Ví dụ |
|---|---|---|
| **Security** | Hard gate | No hardcoded credentials, no public IPs |
| **Compliance** | Hard gate | PII not stored outside compliance boundary |
| **Architecture** | Hard gate | No layer boundary violations |
| **Resource** | Configurable | CPU/memory limits per environment |
| **Cost** | Configurable | Budget threshold per agent run |
| **Supply chain** | Hard gate | Only signed images from trusted pipelines |
| **AI-specific** | Hard gate | Scan for risky patterns in AI-generated code |

---

## 7. LLM Readiness Harness — CI/CD Quality Gates

### Readiness = deployment decision

> LLM Readiness Harness (2026): "A readiness harness that combines automated evaluation, observability, and CI gates, then surfaces cost-utility frontiers for deployment decisions."
> — [arxiv:2603.27355](https://arxiv.org/abs/2603.27355)

```
Readiness Harness:
  → NOT just "does it work?"
  → BUT "is it READY TO SHIP?"

Readiness score R = Σ(wi × mi):
  → Workflow success
  → Policy compliance
  → Groundedness (faithfulness)
  → Retrieval hit rate
  → Cost per task
  → P95 latency

Scenario-weighted:
  cost-first:  prioritize cost efficiency
  risk-first:  prioritize policy compliance & groundedness
  SLA-first:   prioritize latency & availability

Key insight:
  "Higher textual quality does NOT necessarily maximize utility
   once cost, latency, groundedness, and policy constraints
   are considered."
```

### CI quality gates

```
CI Gate Pipeline:

  1. Agent generates code/changes
  2. GATE 1: Linters & formatters (syntax, style)
  3. GATE 2: Type checks (compile-time safety)
  4. GATE 3: Unit tests (behavioral correctness)
  5. GATE 4: Structural tests (architectural compliance)
  6. GATE 5: Policy gates (security, compliance)
  7. GATE 6: Integration/E2E tests (end-to-end correctness)
  8. GATE 7: Readiness score (multi-dimensional quality)

  ANY gate fails → REJECT, feedback to agent
  ALL gates pass → ACCEPT, merge/deploy

Progressive enforcement:
  1. Deploy policies in AUDIT MODE first (log, don't block)
  2. Review violation logs, refine rules
  3. Enable ENFORCEMENT in staging
  4. Promote to production with monitoring
  5. Track rejection rates, violation patterns, latency
```

---

## 8. Linting vs Architectural Validation

### Phân biệt rõ ràng

```
LINTING:
  → Checks SYNTAX and STYLE
  → "Variables should be camelCase"
  → "Remove unused imports"
  → "Indent with 4 spaces"
  → LOCAL: one file at a time
  → Automated and accepted by developers
  → KEEPS CODE READABLE

ARCHITECTURAL VALIDATION:
  → Checks STRUCTURE
  → "This module shouldn't depend on that module"
  → "All repositories must implement this interface"
  → "Security operations must go through this handler"
  → GLOBAL: needs to see WHOLE system
  → Often skipped because "seen as bureaucracy"
  → KEEPS CODE MAINTAINABLE

Both are necessary:
  → Lint keeps code readable
  → Architecture keeps code maintainable
  → Architectural constraints MORE IMPORTANT than lint rules
     because they preserve LONG-TERM coherence
```

### AI-native enforcement

> "AI agents need architectural constraints MORE than human developers because they operate without intuition."
> — Bitloops

```
Human developer:
  → Builds mental model of system over years
  → Knows where to put things
  → Consciously decides to follow/violate boundaries

AI agent:
  → Processes tokens, NOT architectural intent
  → No mental model, only training patterns + context
  → Optimizes for "solve prompt", not "maintain structure"

→ Constraints become your CONTROL SURFACE
→ How you translate "what I value in this system"
   into rules the AI can't break
→ Difference between:
   "Your code violates the architecture" (useless)
   vs
   "Presentation layer can't access database layer directly
    because it violates our layered architecture—
    you need to go through the service layer" (actionable)
```

---

## 9. Thiết kế Structural Safety cho Harness

### Enforcement stack

```
┌────────────────────────────────────────────────────────┐
│              STRUCTURAL SAFETY STACK                     │
├────────────────────────────────────────────────────────┤
│                                                          │
│  Layer 1: CODE LINTING (per-file)                       │
│  ┌────────────────────────────────────────────────────┐ │
│  │ ESLint, Pylint, rustfmt, gofmt                     │ │
│  │ Syntax, style, naming conventions                  │ │
│  │ Custom rules cho domain-specific patterns          │ │
│  │ Fast: runs on every save/commit                    │ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
│  Layer 2: TYPE CHECKING (compile-time)                  │
│  ┌────────────────────────────────────────────────────┐ │
│  │ TypeScript strict mode, Scala capture checking     │ │
│  │ Capability tracking, information flow control      │ │
│  │ Strongest guarantees, zero runtime overhead        │ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
│  Layer 3: STRUCTURAL TESTS (architecture-wide)          │
│  ┌────────────────────────────────────────────────────┐ │
│  │ ArchUnit, dependency-cruiser, custom validators    │ │
│  │ Module boundaries, dependency direction            │ │
│  │ Circular dependency detection                      │ │
│  │ Needs GLOBAL view of system                        │ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
│  Layer 4: POLICY GATES (CI/CD enforcement)              │
│  ┌────────────────────────────────────────────────────┐ │
│  │ OPA, Kyverno, promptfoo, custom gates              │ │
│  │ Security policies, compliance rules                │ │
│  │ Hard gates: violation = REJECT (no override)       │ │
│  │ Readiness scores: multi-dimensional quality        │ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
└────────────────────────────────────────────────────────┘
```

### Implementation checklist

```
□ Core architectural constraints defined as machine-readable rules?
□ Layer boundary constraints in place? (controllers ≠ db)
□ Dependency direction enforced? (no upward deps)
□ Circular dependency detection active?
□ Module isolation rules defined?
□ Naming conventions enforced via linter?
□ Security boundaries tested? (auth, audit)
□ Type checking enabled with strict mode?
□ Structural tests (ArchUnit) in CI pipeline?
□ Policy gates as hard blocks in CI?
□ Error messages actionable? (explain WHY + suggest HOW)
□ Policies deployed in audit mode first?
□ Violation rates tracked over time?
□ Agent config files excluded from agent modification?
□ Rules version-controlled in Git alongside code?
```

### Mitchell Hashimoto's loop

```
REACTIVE STRUCTURAL IMPROVEMENT:

1. Agent generates code that compiles and passes tests
   BUT violates architectural boundary

2. Observe violation (via structural test failure)

3. Add structural rule to prevent recurrence:
   → Add ArchUnit test
   → Add custom linter rule
   → Add to AGENTS.md
   → Add policy gate

4. Agent CANNOT make same structural violation again
   → Environment-enforced, not hope-based

5. Repeat: each violation → new rule
   → Architecture becomes MORE machine-readable over time
   → "Every time agent makes mistake → engineer environment
      so it can't make that specific mistake again"
```

---

## 10. Anti-patterns

### 10.1 Architecture as documentation only

```
❌ Design document: "Follow clean architecture"
   → Nobody reads
   → Agent CANNOT read design docs by default
   → No enforcement mechanism

✅ Architecture as executable tests:
   → ArchUnit: classes().that().resideIn("controllers")
     .should().notDependOn("db")
   → Build fails on violation
   → Agent MUST comply
```

### 10.2 Linting without architectural validation

```
❌ ESLint for syntax + style only:
   → Code looks pretty but architecture decays
   → "Clean code" that's structurally rotten

✅ ESLint for syntax + ArchUnit for structure:
   → Code readable AND maintainable
   → Both local and global checks
```

### 10.3 Soft warnings instead of hard gates

```
❌ "Warning: possible policy violation"
   → Agent ignores warnings
   → Developer rubber-stamps approval
   → Violations accumulate silently

✅ Hard gate: "BLOCKED: policy violation. Cannot merge."
   → No bypass for critical policies
   → Enterprise denylist = non-negotiable
```

### 10.4 Too many constraints too fast

```
❌ 50 architectural rules on day 1:
   → Constraint fatigue
   → Developers/agents ignore all of them
   → Noise overwhelms signal

✅ Start with 3-5 core constraints:
   → "No circular dependencies"
   → "No layer boundary violations"
   → "Security ops must be audited"
   → Add more ONLY if they prevent real problems
   → High-value rules only
```

### 10.5 Generic error messages

```
❌ "Architecture violation detected"
   → Agent doesn't know what to fix
   → Retries same approach

✅ Specific, actionable feedback:
   → "controllers.UserController cannot import db.UserRepository
      because presentation layer cannot access data layer directly.
      Use UserRepository through UserService in application layer."
   → Agent knows EXACTLY what to change
```

### 10.6 No progressive deployment

```
❌ Enable strict enforcement immediately:
   → Existing violations break everything
   → Team loses trust in structural tests

✅ Progressive deployment:
   1. Audit mode first (log violations, don't block)
   2. Fix obvious violations
   3. Mark legacy exceptions
   4. Enable enforcement on NEW code only
   5. Gradually tighten on legacy code
```

---

## 11. Nguồn tham khảo

### Research Papers

| Paper | Key Finding |
|---|---|
| Safety Harness [arxiv:2603.00991](https://arxiv.org/abs/2603.00991) | Type-system tracked capabilities (Scala 3); safe mode restricts agent code; compile-time safety guarantees |
| LLM Readiness Harness [arxiv:2603.27355](https://arxiv.org/abs/2603.27355) | CI/CD quality gates; readiness scores; scenario-weighted deployment decisions |
| Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477) | Model-harness co-training; agent trained within harness constraints |

### Thực hành

| Source | Nội dung |
|---|---|
| [OpenAI — Harness Engineering](https://openai.com/index/harness-engineering/) | 1M LOC, 0 manual code; layered architecture enforced by linters and tests |
| [Mitchell Hashimoto](https://mitchellh.com/writing/my-ai-adoption-journey) | "Engineer environment so agent can't make same mistake again"; add linters, checks, tools |
| [Louis Bouchard — Missing Layer](https://www.louisbouchard.ai/harness-engineering/) | "More structural tests. More logs, traces, and replayability. Prompting is the easiest part." |
| [Bitloops — Architectural Constraints](https://bitloops.com/resources/governance/architectural-constraints-for-ai-agents) | AI agents need constraints MORE than humans; layer boundaries, dependency rules, enforcement mechanisms |
| [Platform Engineering — Policy as Code](https://platformengineering.org/blog/policy-as-code) | OPA, Gatekeeper, Kyverno; admission controllers; progressive enforcement |
| [LangChain — Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) | Same model, only harness change: outside Top 30 → Top 5 |

---

## Tiếp theo

- **Phase 5.4: Generator-Evaluator Pattern** → GAN-inspired loop, separate agent evaluates quality, grading criteria
- **Phase 6: Observability** → logging, tracing (OTel), quality metrics, CI dashboards
- **Phase 7: Long-running** → sprint-based execution, context resets, structural drift prevention

---

*Research compiled April 2026 từ: Safety Harness (EPFL) · LLM Readiness Harness · Composer 2 (Cursor) · OpenAI · Mitchell Hashimoto · Louis Bouchard · Bitloops · Platform Engineering*
