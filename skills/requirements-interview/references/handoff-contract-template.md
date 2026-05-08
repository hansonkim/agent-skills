# Handoff Contract Template

`handoff-contract.md` lets any later agent or CLI continue without relying on
the original chat context.

Write this artifact in the user's working language. In a Korean interview, use
Korean headings and field labels. Keep commands such as `/goal`, `phase-harness`,
and `/adr --check` unchanged.

```md
# 핸드오프 계약: <제목>

## 진실의 원천
- PRD / Brief: ./prd.md
- 인터뷰 원장: ./interview-ledger.md
- ADR 후보: ./adr-candidates.md

## 먼저 읽을 것
1. ./prd.md
2. ./interview-ledger.md
3. ./adr-candidates.md

## 반드시 보존할 것
- <후속 작업이 조용히 바꾸면 안 되는 결정 ID와 제약>

## 사용자 승인 후 변경 가능
- <명시적 확인 후에만 변경 가능한 항목>

## 알려진 미결 질문
- <구현에 영향을 줄 수 있는 OQ ID>

## 권장 실행 경로
- direct implementation | /goal | phase-harness | manual decision first
- 이유:

## 구현 전 확인
- 원장이 수정되었다면 조정한다.
- 차단성 미결 질문을 확인한다.
- 해당하면 데이터/보안 게이트를 확인한다.

## PR / 머지 / 전달 전 확인
- 프로젝트에 맞는 테스트 또는 검증을 실행한다.
- 코드 또는 설계 변경에 ADR 후보가 포함되면 `/adr --check`를 실행한다.
- ./adr-candidates.md를 ADR context로 사용한다.

## 하지 말 것
- <명시적 비범위와 금지된 우회>
```

## Routing Guidance

- Use direct implementation for small, clear, low-risk work.
- Use `/goal` when work should continue as a concrete objective, possibly in a
  fresh session.
- Use `phase-harness` when work has three or more meaningful phases, multiple
  domains, migration/rollout risk, or requires repeated verification gates.
- Use manual decision first when blocking open questions affect scope, data,
  security, architecture, or cost.
