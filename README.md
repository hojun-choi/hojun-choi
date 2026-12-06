<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
  <img alt="최호준 · Hojun Choi — Backend Developer" src="assets/header-light.svg" width="100%" />
</picture>

<br />

### About Me

재미있어 보이는 기술이나 문제가 있으면 직접 만들어 보며 익히는 성격입니다. 덕분에 Go·Java/Spring·Node.js 백엔드부터 PostgreSQL·Redis, AI 에이전트 워크플로까지 다양한 스택을 폭넓게 시도해 보고 있습니다.

요즘은 실시간 거래 백엔드 프로젝트를 운영하며 마주한 정합성·DB 병목 문제를 정리하고, OpenCode에서 여러 모델을 역할별로 묶은 에이전트 워크플로를 구성해 개발·검증에 활용하고 있습니다.

---

### Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/hojun-choi/crosscarry-lab-public">crosscarry-lab</a></h4>
      <sub>2026.03 – 2026.08 · 1인 설계·개발 · Go · Redis · WebSocket · Next.js</sub>
      <br /><br />
      6개 거래소의 실시간 시세·계정 상태를 <strong>별도 DB 없이 Redis 공유 스냅샷</strong>으로 통합하고 김프·신규 상장·헤지 거래를 실행하는 자동매매 백엔드
      <br /><br />
      <ul>
        <li>흩어진 API·WS 호출을 단일 수집기·화이트리스트 코드 정적 검사로 통제</li>
        <li>추가 폴링 없는 공유 스냅샷 &amp; 잔고 값·조회 상태 분리(0 오인 차단)</li>
        <li>WS–API 하이브리드 미체결 주문 동기화(계정당 <code>O(1)</code>) 및 역전 차단</li>
      </ul>
      <a href="https://github.com/hojun-choi/crosscarry-lab-public"><strong>아키텍처·화면 보기 →</strong></a> &nbsp;·&nbsp; <a href="https://github.com/hojun-choi/trading-systems-notes/blob/main/docs/crosscarry-lab_KR.md">설계 노트</a>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/hojun-choi/hyper-trade-public">hyper-trade</a></h4>
      <sub>2026.11 – 2026.12 · 1인 설계·개발 · Node.js · PostgreSQL · SQL · Docker</sub>
      <br /><br />
      Hyperliquid 지갑 체결을 실시간 감시해 Coinone(현물)·Binance(선물)에 자동 카피 주문을 실행하는 백엔드
      <br /><br />
      <ul>
        <li>10만 지갑 선정 쿼리를 DB 윈도우 함수·최소 락·배치 UPDATE로 <strong>7.5초 → 0.77초</strong> 단축 (동시 주문 p95 3.3–3.4ms)</li>
        <li>기동 시 미추적 80만 행 적재를 줄여 21초+ 지연·OOM 해소</li>
        <li>지갑 활동 갱신을 정렬 락·조건부 배치로 전환(<code>3→1 TX</code>, 무변경 버전 증가 0)</li>
      </ul>
      <a href="https://github.com/hojun-choi/hyper-trade-public"><strong>아키텍처·화면 보기 →</strong></a> &nbsp;·&nbsp; <a href="https://github.com/hojun-choi/trading-systems-notes/blob/main/docs/hyper-trade_KR.md">설계 노트</a>
    </td>
  </tr>
</table>

- **Agent Workflow** — [hojun-choi/agent-workspace-native](https://github.com/hojun-choi/agent-workspace-native)  
  최근 사용 중인 OpenCode 멀티 모델 에이전트 하네스(`AGENTS.md` + `implementation-workflow` 스킬, Codex OAuth·OpenAI API·DeepSeek·Gemini)와 Tailscale 기반 셀프 호스팅 통합 포털 구성
- **Engineering Notes** — [hojun-choi/trading-systems-notes](https://github.com/hojun-choi/trading-systems-notes)  
  자동매매 시스템을 설계·운영하며 정리한 아키텍처, 실행 정합성, 장애 대응, 보수적 제어 기록 (`cex-arbitrage`, `binance-flash-bot`, `crosscarry-lab`, `hyper-trade` · KR/EN)

---

### Tech Stack

| Category | Stack |
|---|---|
| **Backend** | `Go` · `Java / Spring` · `Node.js` |
| **Database** | `PostgreSQL` · `Redis` · `SQL` · `MyBatis` |
| **Frontend** | `TypeScript` · `Vue.js` · `Next.js` |
| **Infra & Tools** | `Linux` · `Docker` · `Git` |

---

### Experience & Credentials

- **㈜아이오시스 · 개발 인턴** *(2024.09 – 2025.02 · 5개월 · 업무 전담)*  
  사내 웹 Vanilla JS → Vue.js 점진 전환, MSSQL 프로시저 → Spring/MyBatis 이관, PMS(사내 업무관리 시스템) 일일 기록 기반 주간 업무보고 자동화 제안·구현·배포
- **학력**: 숭실대학교 AI소프트웨어학과 *(2027.02 졸업 예정)*
- **자격증**: 정보처리기사 · SQLD

---

### Contact

- Email: [dhgyd0221@gmail.com](mailto:dhgyd0221@gmail.com)
- GitHub: [github.com/hojun-choi](https://github.com/hojun-choi)
