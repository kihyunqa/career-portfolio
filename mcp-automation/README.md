# Claude MCP 자동화

매 릴리즈 반복되는 TC 작성 · 문서화 · 팀 알림을 Claude Desktop + MCP 서버 5개로 한 흐름에 연결했습니다.

> TC는 가상의 로그인·결제 서비스를 기준으로 만든 데모입니다.

## 흐름

| 단계 | 내용 | 사용한 것 |
|---|---|---|
| 1 | 기능명세 분석 | LLM |
| 2 | TC 자동 생성 | Filesystem MCP |
| 3 | E2E 테스트 실행 | Playwright MCP |
| 4 | 결과 배포(GitHub 커밋) | GitHub MCP |
| 5 | 문서화·알림 | Notion MCP, Slack MCP |

## 실제로 동작한 결과

### Notion MCP
Claude Desktop에서 notion MCP 명령 한 번으로 "로그인 기능 테스트케이스" 페이지가 자동 생성됐습니다.
- 페이지 자동 생성 확인
- 해피패스·네거티브·엣지케이스 분류 기록

![Notion TC 자동 생성](https://kihyunqa.github.io/qa-portfolio/screenshots/notion-tc-page.png)

[MCP TC 파일 보기](https://github.com/kihyunqa/qa-portfolio/blob/main/testcase_mcp-integration.md)

### Slack MCP
slack MCP로 채널에 QA 알림을 실제로 발송했고, TC 파일이 바뀌면 GitHub Actions가 알림을 보냅니다.
- QA 완료 메시지 실제 발송 확인
- TC 파일 변경 시 커밋·작성자·링크 자동 전달

![Slack 알림 발송](https://kihyunqa.github.io/qa-portfolio/screenshots/slack-notification.png)

[알림 워크플로 코드](https://github.com/kihyunqa/qa-portfolio/blob/main/.github/workflows/qa-notify.yml)

## 함께 볼 자료

- [Playwright spec 12개](https://github.com/kihyunqa/qa-portfolio/tree/main/playwright-tests)
- [커밋 이력](https://github.com/kihyunqa/qa-portfolio/commits/main)
- [TC 관리 툴 데모](https://kihyunqa.github.io/qa-portfolio/tc-manager/)
- [테스트케이스 샘플](../tc-samples/README.md)
