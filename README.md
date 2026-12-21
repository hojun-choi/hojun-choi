<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
  <img alt="필요한 복잡성만 남기는 개발자, 최호준" src="assets/header-light.svg" width="100%" />
</picture>

<sub>
  <a href="mailto:dhgyd0221@gmail.com">dhgyd0221@gmail.com</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/hojun-choi/crosscarry-lab-public">CrossCarry-Lab</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/hojun-choi/hyper-trade-public">Hyper-Trade</a>
</sub>

<br />

## About Me

> 문제를 본질적인 요소로 분해하고, **핵심 흐름**을 최대한 단순하고 명확하게 드러나도록 고민합니다.  
> 예외 상황마다 분기 처리를 덧대기보다, 일관된 추상화와 공통 구조로 엣지 케이스를 격리해 핵심 비즈니스 로직을 간결하게 유지하고자 합니다.

- **경험** — 5개월간의 인턴십에서 Java, Spring Boot, Vue.js로 레거시 시스템 개선, 신규 기능 개발, 업무 자동화를 수행하며 실무 감각을 익혔습니다. 개인 프로젝트에서는 Go, PostgreSQL, Redis 기반의 실시간 데이터 파이프라인과 거래 시스템을 구축하며 **동시성 제어 · 데이터 정합성 · 외부 API의 불확실성**을 다루는 역량을 길렀습니다.

- **탐구** — AI로 코드 작성 비용이 낮아질수록 올바른 구조를 판단하고 시스템의 한계를 검증하는 역량이 더욱 중요해진다고 생각합니다. 프레임워크의 추상화 너머에 있는 시스템 내부 동작 원리와 효율적인 자원 관리(**메모리 · 동시성 · 네트워크 I/O**)를 깊이 있게 탐구하며 견고한 백엔드 설계로 연결하고 있습니다.

## Projects

### [CrossCarry-Lab](https://github.com/hojun-choi/crosscarry-lab-public)
<sub>Go · Redis · WebSocket</sub>

- 6개 거래소의 실시간 시세·계정 상태를 Redis 공유 스냅샷으로 통합한 거래소 연동 및 주문 관리 시스템
- 주문 재처리 정책, WS–API 하이브리드 미체결 주문 동기화 및 공유 계좌의 관리 책임 설계
- 단일 수집기 통제와 잔고 값·조회 상태 분리를 통해 외부 시스템의 불확실성과 데이터 정합성 문제 제어

### [Hyper-Trade](https://github.com/hojun-choi/hyper-trade-public)
<sub>Go · PostgreSQL · WebSocket · Docker</sub>

- Hyperliquid 지갑 체결을 실시간 추적해 Coinone·Binance 계좌에 주문을 동기화하는 카피트레이딩 백엔드
- 원천 체결·계좌 주문·누적 Delta(미반영 수량) 장부 분리 및 거래 주기 중심의 데이터 모델링
- 메모리 기반 주문 판단·로컬 저널 비동기 반영과 주문 ID 대조를 통한 연결 단절·재시작 상태 복구

## Experience

### ㈜아이오시스
<sub>2024.09 – 2025.02 · 개발 인턴 (5개월)</sub>

- 사내 웹 프론트엔드 Vanilla JS → Vue.js 전환
- 사내 웹 백엔드 리팩토링 및 MSSQL 프로시저 기반 레거시 로직을 Spring / MyBatis로 이관
- PMS(사내 업무관리 시스템) 일일 기록 기반 주간 업무보고 자동화 제안·구현·배포

## Technical Skills

<table>
  <tr>
    <td><strong>Languages</strong></td>
    <td>Go · Java · Python</td>
  </tr>
  <tr>
    <td><strong>Backend</strong></td>
    <td>Spring Boot · REST API · WebSocket</td>
  </tr>
  <tr>
    <td><strong>Frontend</strong></td>
    <td>Vue.js</td>
  </tr>
  <tr>
    <td><strong>Database</strong></td>
    <td>PostgreSQL · Redis · MSSQL</td>
  </tr>
  <tr>
    <td><strong>Infra &amp; Tools</strong></td>
    <td>Linux · Docker · AWS · Git</td>
  </tr>
</table>

## Education &amp; Certifications

- 숭실대학교 AI소프트웨어학부
- 정보처리기사 · SQLD