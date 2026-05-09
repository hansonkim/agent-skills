# Convergence Check

Use this before closing the interview. The purpose is to ensure the system has
questioned itself into clarity without pretending that repetition is the same as
understanding.

## Principle

Do not use a fake numeric rule such as `ontology similarity >= 0.95` unless a
real ontology extraction and comparison tool is available. A number produced by
intuition or generic summarization is not evidence.

If a real ontology comparison tool exists, treat the score as supporting
evidence only. The interview may close only when both are true:
- ontology similarity is at or above the configured threshold
- the qualitative convergence gate below passes

## Requirements Ontology

For this skill, the requirements ontology is the structured graph implied by the
Interview Ledger:

- Nodes: goal, audience, output, scope, non-scope, `REQ-*`, `DEC-*`, `ASM-*`,
  `OQ-*`, `IMPACT-*`, `ADR-CAND-*`, success criteria, verification criteria.
- Edges: affects, depends on, supports, supersedes, blocks, verifies, rejects,
  and hands off to.

The interview converges when this graph is coherent enough for a future agent to
execute without guessing user judgment.

## Qualitative Gate

Mark the convergence check `converged` only when all are true:

1. **Ledger coherence**
   - No confirmed requirement conflicts with another confirmed requirement.
   - Superseded decisions are marked as such.
   - Assumptions are either accepted, validated, or clearly marked as risk.

2. **Traceability**
   - PRD/brief sections trace back to ledger IDs.
   - ADR candidates trace back to decision IDs.
   - Handoff contract identifies what must be preserved.

3. **No new high-impact questions**
   - The latest user answer did not create a new unresolved question affecting
     scope, data/security, architecture, operations, cost, schedule, or
     verification.

4. **Open questions are controlled**
   - Every blocking `OQ-*` has an owner and next decision point.
   - Non-blocking open questions are safe to carry into handoff.

5. **User-facing clarity**
   - The current frame summary is clear enough for the user to confirm or
     correct.
   - The agent can explain what would change if any remaining assumption is
     false.

## Ledger Entry

Record the check in `interview-ledger.md`:

```md
## 수렴 점검
- 판정: converged | continue
- 원장 일관성:
- PRD 추적성:
- 새 고영향 질문:
- 차단성 미결 질문:
- 사용자 확인:
- 계속 인터뷰해야 하는 이유:
```

Use `continue` instead of `converged` when:
- a newly answered question changes the scope or success criteria
- two confirmed items conflict
- a blocking open question has no owner
- an ADR candidate lacks the decision it is based on
- the PRD cannot be traced back to ledger IDs
- the handoff contract would require a future agent to guess user judgment

When the check is `continue`, ask the single highest-impact follow-up question
instead of closing the interview.
