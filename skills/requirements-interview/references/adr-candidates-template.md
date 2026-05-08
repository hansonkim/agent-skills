# ADR Candidates Template

`adr-candidates.md` records decisions that may deserve an Architecture Decision
Record later. This file is not a final ADR. It is context for `/adr --check` or
manual ADR creation after implementation.

Write this artifact in the user's working language. In a Korean interview, use
Korean headings and field labels, while keeping `ADR-CAND-*`, `DEC-*`, `REQ-*`,
commands, and accepted technical terms unchanged.

```md
# ADR 후보: <제목>

## 원본
- 인터뷰 원장: ./interview-ledger.md
- PRD / Brief: ./prd.md

## 후보

### ADR-CAND-001: <결정 제목>
- 상태: candidate | not-needed | promoted-to-ADR | superseded
- 결정 ID: DEC-001, DEC-002
- 요구사항 ID: REQ-001
- ADR이 필요할 수 있는 이유:
  - <아키텍처, 운영, 보안, 데이터, 의존성, 비용 영향>
- 배경:
  - <이 결정이 나온 이유>
- 제안 결정:
  - <결정 요약>
- 검토한 대안:
  - <대안>: <기각 사유>
- 결과:
  - 긍정:
  - 부정 / 트레이드오프:
  - 후속 작업:
- 시점:
  - before implementation | before PR | after implementation
- 후속 확인:
  - 구현 후 `/adr --check`를 실행하고 이 후보를 context로 사용한다.
```

## Candidate Criteria

Create an ADR candidate when a decision affects any of:
- architecture or module boundaries
- data model, storage, retention, or privacy posture
- security controls, authentication, authorization, or auditability
- external dependencies, SaaS, cloud, or LLM/vendor behavior
- operational rollout, rollback, monitoring, or support burden
- cost, performance, scalability, or reliability tradeoffs

Do not create candidates for purely editorial wording, simple task priority, or
implementation details that can change without affecting the decision.
