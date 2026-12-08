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

- baseline 대비 `REGRESSION` / `FIXED` / `NEW` 판정, 만료일 있는 위험 수용 대장
- 보안 헤더, TLS, 쿠키를 **지시어 단위로 파싱**해 값의 강도까지 검증
  (HSTS는 https 응답에서만 인정, CSP 와일드카드 script 소스 FAIL, TLS 1.2 미만 FAIL, `SameSite=None`은 `Secure` 필수)
- 스캐너 자체 SSRF 가드: 사설 대역, IPv6 ULA, NAT64 안의 메타데이터 주소까지 차단
- 대상이 계속 죽어 있으면 게이트가 매 회차 실패 (초록불 착시 방지)
- GitHub Actions 일일 자동 스캔, 테스트 130

`Spring Boot` `Java 17` `JUnit`

</td>
<td width="50%" valign="top">

### [advisory-watcher](https://github.com/leekh8/advisory-watcher)
**보안 권고문 수집기**

- KISA 보호나라 + Fortinet PSIRT RSS 정기 수집
- **신규 권고문만** 탐지 (UNIQUE 제약 dedup), 발송 실패분은 큐에 남아 재시도
- 알림 채널 2개: GitHub 이슈(Secrets 불필요), Gmail
- 피드를 바깥 입력으로 취급: 엔티티 선언 거절, 크기 상한, 마크다운과 로그 명령 주입 차단
- **의존성 0**, Python 표준 라이브러리만. 테스트 44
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

- URL 입력 → 동일 호스트 링크 수집 → 표준 sitemap 렌더
- 브라우저에서 미리보기, 복사, 다운로드
- 사용자 입력 URL을 다루므로 SSRF 가드 적용

`Node` `Express` `Puppeteer`

</td>
<td width="33%" valign="top">

### [vmpulse](https://github.com/leekh8/vmpulse)
**vSphere 인벤토리 수집 CLI**

- vCenter VM 목록, 헬스체크 조회 후 CSV 내보내기
- TLS 검증 기본, 리다이렉트로 세션 토큰 유출 차단, CSV 수식 주입 방지
- 의존성 0 (표준 라이브러리만). Google Sheets 동기화는 다음 단계

`Python`

</td>
<td width="33%" valign="top">

### [MeetScribe](https://github.com/leekh8/MeetScribe)
**회의 녹음 → 마크다운 회의록**

- **완전 오프라인 STT**: 오디오가 기기 밖으로 안 나감
- faster-whisper 전사 → 도메인 용어 교정 → 화자 분리 → 요약
- 전사, 교정, 렌더는 네트워크 없이 동작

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

- 규칙 기반 요약, 이모지, 참고링크 자동 추출
- JWT 인증 (Access + Refresh)
- KaTeX 수식, 다크모드, i18n

`React` `Spring Boot` `Flask` `PostgreSQL`

</td>
<td width="50%" valign="top">

### [TimeTrack](https://github.com/leekh8/TimeTrack)
**뽀모도로 타이머 + TODO** | [▶ Live](https://time-track-psi.vercel.app/)

- 백그라운드 탭 타이머 드리프트 해결 (벽시계 재계산)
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
- 본인 uid로만 작성하는 보안 규칙

`Flutter` `Firebase`

</td>
</tr>
</table>

## 📱 App, Game

<table>
<tr>
<td width="33%" valign="top">

### [finimondo](https://github.com/leekh8/finimondo)
**카드 셰딩 게임, 오프라인 싱글** | [▶ Live](https://leekh8.github.io/finimondo/)

- 규칙 엔진 = UI와 분리된 순수 함수
- AI 3인, 드로우 중첩, 덱 재활용
- 단위 테스트 14

`Flutter` `Dart`

</td>
<td width="33%" valign="top">

### [finimondo-web](https://github.com/leekh8/finimondo-web)
**실시간 멀티플레이 카드 배틀** | [▶ Live](https://finimondo-web.onrender.com/)

- WebSocket 기반 방 생성, 대전
- 룰 엔진 단위 테스트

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

> 실무에서 만난 버그를 원인까지 추적해 기록, **57편** (주 1회)

| 시리즈 | 글 |
|---|---|
| **React 버그 해부** | [stale closure](https://leekh8.github.io/react-stale-closure-timer/), [useCallback deps](https://leekh8.github.io/react-useCallback-deps/), [백그라운드 탭 타이머 드리프트](https://leekh8.github.io/react-background-timer-drift/), [react-beautiful-dnd + StrictMode](https://leekh8.github.io/react-beautiful-dnd-strictmode/) |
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
