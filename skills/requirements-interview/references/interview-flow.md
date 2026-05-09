# Interview Flow

The interview moves from broad frame to detailed constraints. Do not ask a full
checklist at once. Ask the next highest-impact question, then update the ledger.

Keep the interview and all user-facing artifact updates in the user's working
language. If the user is answering in Korean, write questions, checkpoint
summaries, ledger entries, PRD sections, and handoff text in Korean.

## Phase 1: Frame

Goal:
- What outcome should exist when this is done?

Audience:
- Who will use, read, approve, or be affected by it?

Output:
- What artifact or result should be produced?

Checkpoint:
- Confirm goal, audience, and output before detailed scope questions.

## Phase 2: Boundary

Scope:
- What must be included?

Non-scope:
- What must not be included even if adjacent?

Constraints:
- Time, cost, tools, runtime, compatibility, data, security, and approval limits.

Checkpoint:
- Confirm scope and non-scope before success criteria.

## Phase 3: Success And Verification

Success:
- What makes the result acceptable?

Verification:
- How can an implementer, reviewer, or user prove it is done?

Failure:
- What outcomes would make the work unacceptable?

Checkpoint:
- Confirm success and verification before detailed tradeoffs.

## Phase 4: Decisions And Impacts

For each material decision:
- record the chosen path
- record alternatives considered
- explain consequences
- identify whether it creates an ADR candidate

## Phase 5: Closure

Close only after:
- the ledger is coherent
- PRD/brief is traceable to ledger IDs
- the convergence check is `converged`
- ADR candidates are captured
- handoff contract tells future agents what to read and preserve

See [convergence-check.md](convergence-check.md) before closing the interview.

## Impact Frame Pattern

Use this for high- and medium-impact questions:

```md
### 질문
<one question>

### 왜 묻는가
<why this decision matters>

### 영향
- scope:
- data/security:
- architecture:
- operations:
- verification:

### 답변에 따른 변화
- If <likely answer A>: <consequence>
- If <likely answer B>: <consequence>
```

Use only the relevant impact areas. Avoid inflated impact claims.

## Choosing The Next Question

Prioritize questions in this order:
1. Blocking scope or success ambiguity.
2. Decisions that change data/security/architecture/operations.
3. Decisions that change cost or schedule.
4. Verification criteria.
5. Documentation and wording refinements.

If a user answer creates new material impact, follow that impact before
continuing the original question path.
