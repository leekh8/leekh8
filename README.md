<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F6FEB,100:8957E5&height=180&section=header&text=leekh8&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Security%20Engineer&descAlignY=58&descSize=18" width="100%"/>

<!-- **웹 취약점 분석 → 보안 점검 자동화 도구 개발**/ -->

<a href="https://leekh8.github.io/">
  <img src="https://img.shields.io/badge/Tech_Blog-222222?style=for-the-badge&logo=githubpages&logoColor=white"/>
</a>
<a href="mailto:kyuhailee@gmail.com">
  <img src="https://img.shields.io/badge/kyuhailee@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>
<a href="https://solved.ac/leekh/">
  <img src="https://img.shields.io/badge/solved.ac-0076C0?style=for-the-badge&logo=leetcode&logoColor=white"/>
</a>

</div>

<br/>

## 🔐 Security

<table>
<tr>
<td width="50%" valign="top">

### [TestWeave](https://github.com/leekh8/TestWeave)
**웹 보안 회귀 스캐너**

- 기준 결과와 비교해 `REGRESSION` / `FIXED` / `NEW` 판정, 위험 수용 기록에 만료일
- 보안 헤더, TLS, 쿠키를 **지시어 단위로 파싱**해 값의 강도까지 검증
  (HSTS는 https 응답에서만 인정, CSP 와일드카드 script 소스 FAIL, TLS 1.2 미만 FAIL, `SameSite=None`은 `Secure` 필수)
- 스캐너 자체 SSRF 방어: 사설 대역, IPv6 ULA, NAT64 안의 메타데이터 주소까지 차단
- 대상이 계속 응답하지 않으면 매 회차 실패로 처리 (잘못된 통과 방지)
- 결과를 SARIF 로 내보내 GitHub Security 탭에 경고로 등록, URL 의 토큰 파라미터는 가려서 기록
- GitHub Actions 일일 자동 스캔, 테스트 147

`Spring Boot` `Java 17` `JUnit`

</td>
<td width="50%" valign="top">

### [advisory-watcher](https://github.com/leekh8/advisory-watcher)
**보안 권고문 수집기**

- KISA 보호나라, Fortinet PSIRT, CISA KEV(실제 악용 확인 취약점) 매일 수집
- UNIQUE 제약으로 중복을 막아 **새 권고문만** 탐지, 보내지 못한 알림은 큐에 남겨 재시도
- 알림 채널 2개: GitHub 이슈(Secrets 불필요), Gmail
- 피드를 외부 입력으로 처리: 엔티티 선언 거절, 크기 제한, 마크다운과 로그 명령 주입 차단
- **Python 표준 라이브러리만 사용**. 테스트 55개
- GitHub Actions 일일 자동 실행

`Python` `GitHub Actions`

</td>
</tr>
</table>

> 📑 [논문 3편](#-papers) (OWASP ZAP 기반 웹 취약점 분석), 블로그 [보안 자동화](https://leekh8.github.io/security-advisory-rss-watcher/), [웹 보안 기초 시리즈](https://leekh8.github.io/)

## 🧰 Tools, Automation

<table>
<tr>
<td width="33%" valign="top">

### [Site-Mapper](https://github.com/leekh8/Site-Mapper)
**사이트맵(sitemap.xml) 생성기**

- 입력한 URL과 호스트가 같은 링크를 모아 표준 형식의 사이트맵 생성
- 브라우저에서 미리보기, 복사, 다운로드
- 사용자가 입력한 URL을 처리하므로 SSRF 방어 적용

`Node` `Express` `Puppeteer`

</td>
<td width="33%" valign="top">

### [vmpulse](https://github.com/leekh8/vmpulse)
**vSphere 인벤토리 수집 CLI**

- vCenter 여러 대와 단독 ESXi 호스트에서 VM 목록, 전원 상태, VMware Tools 상태를 조회해 CSV로 내보내기 (ESXi는 실서버 로그인 검증 전)
- TLS 검증 기본 적용, 인증서 지문 고정, 리디렉션으로 세션 토큰이 새는 것과 CSV 수식 주입 방지
- 표준 라이브러리만 사용. Google Sheets 동기화는 추가 예정

`Python`

</td>
<td width="33%" valign="top">

### [MeetScribe](https://github.com/leekh8/MeetScribe)
**회의 녹음 → 마크다운 회의록**

- **오프라인 음성 인식**: 오디오를 기기 안에서만 처리
- faster-whisper 전사 → 도메인 용어 교정 → 화자 분리 → 요약
- 받아쓰기, 교정, 회의록 생성은 네트워크 없이 동작

`Python` `faster-whisper` `pyannote`

</td>
</tr>
</table>

## 🌐 Web, Full-stack

<table>
<tr>
<td width="50%" valign="top">

### [MD-GGU](https://github.com/leekh8/MD-GGU)
**마크다운 문서 관리 플랫폼** | [▶ Live](https://mdggu-front.onrender.com/)

- 규칙 기반 요약, 이모지, 참고 링크 자동 추출
- JWT 인증 (Access + Refresh)
- KaTeX 수식, 다크모드, i18n

`React` `Spring Boot` `Flask` `PostgreSQL`

</td>
<td width="50%" valign="top">

### [TimeTrack](https://github.com/leekh8/TimeTrack)
**뽀모도로 타이머 + TODO** | [▶ Live](https://time-track-psi.vercel.app/)

- 현재 시각 기준으로 다시 계산해 백그라운드 탭의 타이머 오차 해결
- 드래그 정렬, 다국어, 다크모드

`React` `Express`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [GitGGu](https://github.com/leekh8/GitGGu), [SEO-Booster](https://github.com/leekh8/SEO-Booster)
**에디터 2종**

- GitGGu: 프로필 README 마크다운 에디터 | [▶ Live](https://git-g-gu.vercel.app/)
- SEO-Booster: 작성 중 실시간 SEO 점수 | [▶ Live](https://seo-booster-delta.vercel.app/)

`React` `Vite`

</td>
<td width="50%" valign="top">

### [flutter_chat](https://github.com/leekh8/flutter_chat)
**실시간 채팅** | [▶ Live](https://flutter-8ebe9.web.app/)

- Firebase Auth + Firestore 실시간 구독
- 자신의 uid로만 작성할 수 있게 제한하는 보안 규칙

`Flutter` `Firebase`

</td>
</tr>
</table>

## 📱 App, Game

<table>
<tr>
<td width="33%" valign="top">

### [finimondo](https://github.com/leekh8/finimondo)
**카드를 먼저 다 내면 이기는 게임, 오프라인 1인** | [▶ Live](https://leekh8.github.io/finimondo/)

- 규칙 엔진 = UI와 분리된 순수 함수
- AI 상대 3명, 뽑을 장수 누적, 덱 재사용
- 단위 테스트 14

`Flutter` `Dart`

</td>
<td width="33%" valign="top">

### [finimondo-web](https://github.com/leekh8/finimondo-web)
**실시간 멀티플레이 카드 배틀** | [▶ Live](https://finimondo-web.onrender.com/)

- WebSocket 기반 방 생성, 대전
- 규칙 엔진 단위 테스트

`Node` `React` `WebSocket`

</td>
<td width="33%" valign="top">

### [SwiftType](https://github.com/leekh8/SwiftType)
**타자 연습**

- 정확도, CPM, WPM 계산 로직 분리
- JUnit 테스트

`JavaFX` `Java 17`

</td>
</tr>
</table>

<br/>

## 📝 Tech Blog | [leekh8.github.io](https://leekh8.github.io/)

> 실무에서 만난 버그의 원인을 추적해 주 1회 기록. 총 **57편**

| 시리즈 | 글 |
|---|---|
| **React 버그 원인 분석** | [stale closure](https://leekh8.github.io/react-stale-closure-timer/), [useCallback deps](https://leekh8.github.io/react-useCallback-deps/), [백그라운드 탭 타이머 드리프트](https://leekh8.github.io/react-background-timer-drift/), [react-beautiful-dnd + StrictMode](https://leekh8.github.io/react-beautiful-dnd-strictmode/) |
| **보안 자동화** | [보안 권고문 RSS 수집기](https://leekh8.github.io/security-advisory-rss-watcher/), [Nuclei 스캔 비결정성 추적](https://leekh8.github.io/nuclei-ssh-maxstartups/) |
| **네트워크 기초** | [OSI 7계층](https://leekh8.github.io/osi-7-layers/), [NAT 완전 정복](https://leekh8.github.io/nat-deep-dive/), [DNS 완전 정복](https://leekh8.github.io/dns-deep-dive/) |
| **웹 보안 기초** | OWASP Top 10, API Security, LLM Top 10, JWT/OAuth/세션, [상대가 가진 카드 목록이 WebSocket으로 전송되고 있었다](https://leekh8.github.io/websocket-game-hidden-hand-leak/) |

<br/>

## 📑 Papers

| 제목 | 발행처 | 연도 |
|---|---|---|
| [OWASP ZAP을 이용한 다계층 프로그래밍 언어 Links의 웹 취약점 분석](https://www.dbpia.co.kr/Journal/articleDetail?nodeId=NODE11035877) | 한국정보과학회 | 2021.12 |
| [다계층 프로그래밍언어 Links의 웹 취약점 분석](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE11224401) | 한국정보과학회 | 2022.12 |
| [다계층 프로그래밍 언어 Links의 웹 취약점 분석](http://www.riss.kr/search/detail/DetailView.do?p_mat_type=be54d9b8bc7cdb09&control_no=b2153b3cea019db5ffe0bdc3ef48d419) | 학위 논문 | 2023.02 |

<br/>

## 🛠️ Stack

<div align="center">

**Languages**

![Java](https://img.shields.io/badge/Java-F44336?style=flat-square&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3766AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)

**Backend & Frontend**

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-38B2AC?style=flat-square&logo=tailwindcss&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)

**Security & Automation**

![OWASP ZAP](https://img.shields.io/badge/OWASP_ZAP-000000?style=flat-square&logo=owasp&logoColor=white)
![Nuclei](https://img.shields.io/badge/Nuclei-1F2937?style=flat-square&logo=projectdiscovery&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

<br/>

<img src="https://github-readme-stats.vercel.app/api?username=leekh8&show_icons=true&hide_border=true&theme=graywhite&hide_title=true&card_width=450" />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8957E5,100:1F6FEB&height=120&section=footer" width="100%"/>

</div>
