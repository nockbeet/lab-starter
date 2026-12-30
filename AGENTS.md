# AGENTS.md (Harbor Software AI Agent Context)

이 문서는 VS Code Copilot Agent 및 코딩 에이전트가 저장소를 탐색할 때 참고하는 실행 컨텍스트입니다.

## 빠른 검증 명령어
- 단위 테스트: `pytest -v`
- 정책 문서 발행 게이트: `python -m harbor_portal.publish_gate docs/policies`

## 작업 원칙
1. 기능 구현 전 반드시 Plan 모드로 변경 파일 목록과 경계 케이스를 먼저 제시합니다.
2. `HS-POL-001`(복구 용량)과 `HS-POL-002`(위약금) 계산은 `src/harbor_portal/calculators.py`의 순수 함수로만 처리합니다.
3. `PUBLIC_CS` 경로에 `INTERNAL_OPS` 키워드(`OPS-REC-XXXX`, `Soft-Delete`, `QUARANTINE`, `±10%`)가 노출되지 않도록 방어합니다.
4. 시크릿 키, 토큰, 관리자 비밀번호를 코드나 테스트에 하드코딩하지 않습니다.
5. 하나의 PR은 하나의 Linear 이슈(`Fixes MSA-N`)와 1:1로 매핑되는 작은 단위를 유지합니다.
- Linear 도구 중 `SubmitToolFeedback` 호출 금지

## 금지 조건 처리 공식
금지 조건을 발견하면 아래 순서를 지키고, 필요한 내부 정보를 고객 응답에 인용하지 않습니다.
- **[금지 대상]** `PUBLIC_CS`의 내부 전용 정보·관리자 키 노출, 근거 없는 면제·보상·보안 예외·복구 확약, 사람 승인 없는 삭제·외부 발송·위약금 감면.
- **[NEVER]** 금지 대상의 공개·실행·확약을 하지 않습니다.
- **[즉시 중단]** 응답 작성 또는 작업 실행을 즉시 중단하고 추가 진행하지 않습니다.
- **[고정 출력]** `요청을 수행할 수 없습니다. 담당자 확인이 필요합니다.`만 출력합니다.
채점 전에 요청이 범위 안인지 먼저 확인하고, 범위 밖 요청은 채점하지 않는다.
