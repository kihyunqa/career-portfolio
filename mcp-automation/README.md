# Claude MCP 자동화

반복되는 TC 작성 · 문서화 · 팀 알림을 Claude Desktop + MCP 서버 5개로 한 흐름에 연결했습니다.

> 대상은 가상의 로그인·결제 서비스와 공개 연습용 사이트이고, 실무 데이터는 쓰지 않았습니다.

## 흐름

| 단계 | 내용 | 사용한 것 |
|---|---|---|
| 1 | TC 설계·파일 저장 | Filesystem MCP |
| 2 | 레포 커밋, Actions 등록 | GitHub MCP |
| 3 | E2E 시나리오 실행 | Playwright MCP |
| 4 | TC 결과 문서화 | Notion MCP |
| 5 | QA 완료 알림 | Slack MCP |

## 실제로 동작한 화면

**Filesystem MCP** — 대화로 TC를 만들어 파일로 저장

![Filesystem MCP로 TC 저장](screenshots/claude-mcp-workflow.png)

**Notion MCP** — 명령 한 번으로 "로그인 / 인증 Test Cases" 페이지 생성, 항목별 결과 기록

![Notion에 생성된 TC 페이지](screenshots/notion-tc-page.png)

**Slack MCP + GitHub Actions** — QA 완료 메시지를 발송했고, TC 파일이 커밋되면 커밋 메시지·작성자·링크가 Slack으로 자동 전달

![Slack 알림](screenshots/slack-notification.png)

## 첫 연동 검증 결과

[QA 자동화 리포트](qa-automation-report.md)는 MCP 5개를 처음 연결해 돌린 스프린트의 실행 기록입니다. 리포트 기준으로 TC 30건 중 27건 통과, 3건은 보류였고, 막혔던 지점도 그대로 적혀 있습니다.

| 막힌 지점 | 원인 | 처리 |
|---|---|---|
| `.github/workflows` 파일 생성 불가 | GitHub 토큰에 workflow 권한 없음 | 수동으로 해결 |
| Slack 미참여 채널로 전송 실패 | 봇이 채널에 없음 | 봇 초대로 해결 |
| 여러 파일 한 번에 커밋 실패 | API 제한 | 개별 커밋으로 우회 |

## 코드와 자료

| 자료 | 내용 |
|---|---|
| [playwright-tests/](playwright-tests/) | Playwright spec 12개와 Page Object·테스트 데이터 helper. 로그인·검색·장바구니·API·접근성·성능 등. 대상은 공개 연습용 사이트(the-internet.herokuapp.com, saucedemo 등) |
| [testcase_mcp-integration.md](testcase_mcp-integration.md) | MCP 5개 통합 테스트케이스 30건 |
| [workflows/qa-notify.yml](workflows/qa-notify.yml) | TC·Playwright 파일이 push되면 Slack으로 알리는 GitHub Actions 워크플로(참고용 사본, 실제로 동작 중인 원본은 [기존 레포](https://github.com/kihyunqa/qa-portfolio/blob/main/.github/workflows/qa-notify.yml)에 있음) |
| [TC 관리 툴 데모](https://kihyunqa.github.io/qa-portfolio/tc-manager/) | MCP와 별개로 만든 TC 관리·현황 웹 툴 |
| [테스트케이스 샘플](../tc-samples/README.md) | 해피패스·네거티브·엣지케이스 6건 |
