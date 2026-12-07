# 성기현 — QA Engineer

> QA 6년 9개월. 앱·웹·백오피스부터 IoT, AI 음성까지.
> 사용자 흐름으로 시나리오를 설계하고, 화면 뒤 API까지 확인하고, 자동화는 유지보수 비용을 따져서 고릅니다.

**GitHub**: https://github.com/kihyunqa/career-portfolio

**Claude MCP 자동화** — Claude Desktop + MCP 서버 5개로 TC 생성 → E2E 테스트 → GitHub 커밋 → Notion 문서화 → Slack 알림을 한 흐름으로 연결했습니다. → [자세히 보기](mcp-automation/README.md)

| 사용자 흐름 | 화면 뒤까지 | 자동화 판단 | 끝까지 추적 |
|---|---|---|---|
| 차량 호출 → 예약 → 결제 → 반납까지, 사용자가 지나가는 흐름 기준으로 시나리오 설계 | Swagger로 API를 직접 호출해 요청·응답 정합성 확인. 연동 건은 사용자 앱과 관리자 화면 양쪽 반영까지 검증 | Cypress 레코딩의 유지보수 비용이 절감 효과보다 커서 확대를 보류, 수동 회귀로 전환 → [사례 01](cases/01-automation-scope-decision.md) | 1차 검증 → 수정 → 2차 재검증. VOC는 재현 경로 확보부터 수정 확인까지 → [사례 02](cases/02-partner-api-two-way-check.md), [사례 03](cases/03-vehicle-group-recheck.md) |

## 어디부터 볼까

| 시간 | 문서 |
|---|---|
| 30초 | [이력서](이력서.md) — 경력 6년 9개월 한 장 요약 |
| 3분 | [경력기술서](경력기술서.md) — 회사별 담당 업무와 주요 프로젝트 |
| 5분 | [Claude MCP 자동화](mcp-automation/README.md) — TC 생성부터 Slack 알림까지 한 흐름으로 연결 |
| 5분 | [사례 3건](cases/README.md) — 문제 → 진단 → 조치 → 결과 → 원칙 |
| 더 보기 | [테스트케이스 샘플](tc-samples/README.md) — 해피패스·네거티브·엣지케이스 6건 |

## 그 밖의 자료

MCP 자동화의 실제 구현과 데모는 기존 레포에 있습니다: [github.com/kihyunqa/qa-portfolio](https://github.com/kihyunqa/qa-portfolio)

- [TC 관리 툴 데모](https://kihyunqa.github.io/qa-portfolio/tc-manager/) · [Playwright spec](https://github.com/kihyunqa/qa-portfolio/tree/main/playwright-tests) · [알림 워크플로](https://github.com/kihyunqa/qa-portfolio/blob/main/.github/workflows/qa-notify.yml)

## 연락

kihyun.qa@gmail.com
