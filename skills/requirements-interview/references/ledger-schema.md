# Interview Ledger Schema

`interview-ledger.md` is the live, editable source of truth during the interview.
It records what is confirmed, why it was decided, what changed, and what still
needs judgment. Treat it as user-editable; reconcile it on every resume.

## Language Rule

Write the ledger in the user's working language. Infer it from the interview and
project instructions. In a Korean interview, headings and field labels should be
Korean. Keep only IDs (`REQ-001`), file names, commands, code identifiers, and
accepted technical/domain terms in English when that is clearer.

## Required Sections

```md
# 인터뷰 원장: <제목>

## 메타데이터
- 원장 ID:
- 상태: active | closed
- 산출물 언어:
- 마지막 조정 시각:
- 마지막 조정자:
- 체크섬 메모:
- 수렴 상태: not-checked | converged | continue

## 현재 얼개
- 목표:
- 대상:
- 산출물:
- 범위:
- 비범위:
- 성공 기준:

## 확정 요구사항
### REQ-001: <짧은 제목>
- 상태: proposed | confirmed | superseded | rejected
- 출처: user-answer | manual-edit | code-fact | research
- 내용:
- 영향:
- 의존:

## 결정
### DEC-001: <짧은 제목>
- 상태: proposed | confirmed | superseded | rejected
- 결정:
- 근거:
- 대안:
- 기각 사유:
- 영향:
- 대체한 결정:
- 되돌릴 조건:

## 가정
### ASM-001: <짧은 제목>
- 상태: active | validated | invalidated
- 가정:
- 검증 방법:
- 틀렸을 때 영향:
- 영향:

## 미결 질문
### OQ-001: <짧은 질문>
- 담당: user | agent | external
- 차단 여부: yes | no
- 필요한 시점:
- 미해결 시 영향:

## 영향 기록
### IMPACT-001: <짧은 제목>
- 계기:
- 영역: scope | user | data | security | UX | architecture | operations | cost | schedule | verification | documentation
- 영향:
- 후속 질문:

## ADR 후보
### ADR-CAND-001: <짧은 제목>
- 결정 ID:
- ADR이 필요할 수 있는 이유:
- 시점: before implementation | before PR | after implementation

## 수렴 점검
- 판정: not-checked | converged | continue
- 원장 일관성:
- PRD 추적성:
- 새 고영향 질문:
- 차단성 미결 질문:
- 사용자 확인:
- 계속 인터뷰해야 하는 이유:

## 변경 기록
- <timestamp> <actor>: <changed item IDs and summary>
```

## ID Rules

- Never reuse an ID after deletion.
- If the user removes an item manually, record it as deleted or superseded in
  the next reconciliation rather than silently reusing the number.
- References in PRD, ADR candidates, and handoff contract should point back to
  these IDs.

## Reconciliation Protocol

Run this before asking a new question when the ledger already exists:

1. Read the current ledger.
2. Compare it with the last state known in conversation or metadata.
3. Identify changed, added, deleted, or renumbered IDs.
4. Recalculate impacts for material changes.
5. Summarize:
   - changed items
   - likely affected requirements
   - newly invalidated assumptions
   - ADR candidates affected
6. Ask the user to confirm only when the change creates conflict, expands scope,
   removes a previously confirmed constraint, or changes a high-impact decision.

Use this response shape:

```md
원장 변경이 감지되었습니다.

변경:
- DEC-003: ...

영향:
- REQ-007 재검토 필요
- ADR-CAND-001 근거 변경

확인:
[one question needed to reconcile]
```

If no material conflict exists, state the reconciliation result briefly and
continue with the next highest-impact question.

## Correction Protocol

When a user answer or manual edit changes an earlier decision:

1. Mark the old item `superseded`.
2. Create or update the replacement item.
3. Add an Impact Log entry.
4. Update affected PRD sections and ADR candidates.
5. Ask the next question from the affected area, not from the old linear script.
