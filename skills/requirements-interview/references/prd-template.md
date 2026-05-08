# PRD / Brief Template

Use `prd.md` for product or feature work. For non-product work, keep the same
structure and title it `Work Brief`, `Decision Brief`, or `Personal Task Brief`
when that is clearer.

Write the PRD or brief in the user's working language. In a Korean interview,
use Korean headings and Korean field labels. Keep IDs, file paths, commands, and
accepted technical terms unchanged.

```md
# PRD: <title>

## 상태
- Draft | Review | Approved

## 원본 산출물
- 인터뷰 원장: ./interview-ledger.md
- ADR 후보: ./adr-candidates.md
- 핸드오프 계약: ./handoff-contract.md

## 문제 / 기회
- <해결하려는 문제>
- 출처: REQ-001, DEC-001

## 목표
- <목표>

## 비목표
- <명시적 비범위>

## 사용자 / 대상
- <주요 사용자>
- <부가 대상이 있다면 기재>

## 요구사항
| ID | 요구사항 | 우선순위 | 출처 |
|----|-------------|----------|--------|
| REQ-001 | ... | Must | interview-ledger.md#REQ-001 |

## 반영된 결정
| ID | 결정 | 근거 |
|----|----------|-----------|
| DEC-001 | ... | ... |

## 가정
| ID | 가정 | 검증 |
|----|------------|------------|
| ASM-001 | ... | ... |

## 성공 기준
- <측정 또는 확인 가능한 완료 조건>

## 검증 방법
- <구현자나 검토자가 작동을 증명하는 방법>

## 데이터 / 보안 / 개인정보 메모
- <데이터 등급, 외부 전송, 로그, 접근권한, 보관기간, 승인 필요 여부>

## 운영 제약
- <런타임, 비용, 일정, 배포, 롤백, 지원, 모니터링 제약>

## 미결 질문
| ID | 질문 | 담당 | 차단 여부 |
|----|----------|-------|----------|
| OQ-001 | ... | user | yes |

## 범위 밖 변경
- <후속 에이전트가 조용히 추가하면 안 되는 것>
```

## Writing Rules

- Keep requirements traceable to ledger IDs.
- Do not convert unresolved open questions into assumptions unless the user
  explicitly accepts the assumption.
- Separate product/work requirements from implementation plans.
- Include security/data notes even when the answer is "not applicable" if the
  user request touches customer data, operational logs, external SaaS, RAG,
  downloads, exports, or LLM processing.
