<div align="center">

# 김태희 · TaeHui Kim

### 직접 운영하며, 오래 고쳐 쓸 수 있는 제품을 만듭니다.

**[Antony Studio](https://antonystudio.kr) CEO**<br/>
경북대학교 글로벌소프트웨어융합전공 · 카카오테크캠퍼스 4기

<sub>어떤 문제를 풀려는지 먼저 묻고, 기술을 선택한 이유와 실제로 확인한 결과를 기록합니다.</sub>

<br/>

![GPA](https://img.shields.io/badge/GPA-4.21%20/%204.3-1f6feb?style=for-the-badge)
![TOEIC](https://img.shields.io/badge/TOEIC-925-0a7d33?style=for-the-badge)
![ADsP](https://img.shields.io/badge/ADsP-취득-5319e7?style=for-the-badge)
![SQLD](https://img.shields.io/badge/SQLD-취득-5319e7?style=for-the-badge)

[![Antony Studio](https://img.shields.io/badge/Antony%20Studio-CEO-111827?style=for-the-badge&logo=googlechrome&logoColor=white)](https://antonystudio.kr)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-TaeHui%20Kim-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/taehui-kim-930713412/)
[![Velog](https://img.shields.io/badge/Velog-20C997?style=for-the-badge&logo=velog&logoColor=white)](https://velog.io/@kt_gml/posts)
[![Email](https://img.shields.io/badge/tae1043@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tae1043@gmail.com)

</div>

---

## About Me

제대로 동작하지 않던 병원 홈페이지를 고치고 싶어 웹 개발을 시작했습니다.<br/>
몇 년간 직접 운영하고 다시 만들면서, 기능을 추가할 때 기존 사용자가 겪을 변화까지 생각하게 됐습니다.

지금은 게임을 만들고 운영하는 Product Engineer입니다. AI와 함께 코드를 작성할 때도 제가 설명할 수 있어야 하는 건 세 가지라고 생각합니다.

- **어떤 문제가 있었나?** 주막에서 입금을 확인하려고 테이블을 돌던 경험이 QR 주문 시스템의 출발점이었습니다.
- **왜 이 방법을 골랐나?** Reqover에서는 API 요청별 실행 경로를 찾기 위해 메서드에 진입하는 순간을 기록했습니다.
- **무엇을 확인했나?** 병원 홈페이지를 개편한 뒤 전송량은 줄었지만 주요 콘텐츠가 뜨는 시간은 길어졌습니다. 두 결과를 함께 남겼습니다.

### Now

| | |
| --- | --- |
| 🐜 **Antony Studio** | 토스 주식 투자 게임 「개미 투자자 키우기」 1인 개발, 출시, 운영 |
| 💉 **백신알리미+** | 부모님 예방접종을 가족과 보건소가 함께 챙기는 GovTech 우수상 수상 서비스 (CTO) |
| 📇 **Gitory** | 커밋과 PR을 경험 카드와 자소서로 잇는 서비스 (FE 리드) |
| 🔧 **Reqover** | 2026 오픈소스 개발자대회 동상(에스코어), Spring 요청 추적 오픈소스 |

<sub>[Antony Studio](#antony-studio) · [백신알리미+](#dodal) · [Gitory](#gitory) · [Reqover](#reqover) · [TUG GUARD](#tugguard) · [Members Clinic](#members) · [GROOVE](#groove) · [크누타운 · LAN Kit](#knu-town) · [금융 AI](#kb) · [Medirole](#medirole) · [EasySeqRun](#easyseqrun) · [Persona](#persona)</sub>

### Engineering Decisions

| 개발하면서 생긴 질문 | 설계와 검증 기록 |
| --- | --- |
| 같은 주문이 두 번 들어오면 어떤 응답을 돌려줘야 할까? | [GROOVE · 중복 주문과 상태 변경](#groove) |
| API 하나가 실행한 코드를 어떻게 찾을까? | [Reqover · 계측 범위 결정](https://github.com/reqover-labs/reqover/blob/main/docs/14_jacoco_interop_decision.md) |
| 연결이 끊긴 동안의 움직임을 전부 다시 보내야 할까? | [Campus LAN Kit · 상태 동기화](https://github.com/TaeHuiKKIM/campus-lan-kit/blob/main/docs/architecture.md) |
| 시뮬레이터에서 가장 느린 모델을 왜 실차에 썼을까? | [DeepRacer · 주행 실험 비교](https://github.com/TaeHuiKKIM/deepracer-physical-ai/blob/main/docs/lessons_learned.md) |

---

<a id="antony-studio"></a>

# 🏢 Antony Studio

<sub>게임과 AI 제품을 만들고 직접 운영하는 1인 스튜디오 · CEO · 2026.09 개업</sub>

[![Website](https://img.shields.io/badge/▶%20Website-antonystudio.kr-111827?style=for-the-badge&logo=googlechrome&logoColor=white)](https://antonystudio.kr)

### 🐜 개미 투자자 키우기

출근으로 종잣돈을 모으고, 가상 주식에 투자해 개미를 키우는 게임입니다.<br/>
Apps in Toss에 출시해 **신규 게임, 시뮬레이션 분야 1위**에 올랐습니다.

| 누적 이용자 | 신규 유저 D1 | 신규 유저 D7 | 유료 결제 |
| :---: | :---: | :---: | :---: |
| **72,695명** | **31.46%** | **16%** | **676건** |

<sub>누적 이용자·신규 유저 리텐션 2026.12.02 기준, 유료 결제 2026.10.13 기준 · Threads 519,443회 조회</sub>

<p align="center">
  <img src="https://antonystudio.kr/images/ant-v777-banner-1200.webp" alt="개미 투자자 키우기 — 두 다리 개미의 성장과 투자" width="680"/>
</p>
<p align="center">
  <img src="https://antonystudio.kr/images/ant-v777-home-390.webp" alt="개미 투자자 키우기 — 두 다리 개미와 최신 홈 메뉴" height="440"/>&nbsp;&nbsp;&nbsp;
  <img src="https://antonystudio.kr/images/ant-v777-invest-390.webp" alt="개미 투자자 키우기 — 국내·해외 주식, 코인, 은행을 모은 투자 화면" height="440"/>
</p>

- **성장 루프:** 출근 → 투자 → 진화 → 꾸미기로 이어지며 다시 접속할 이유를 만들었습니다.
- **첫 실행** · 처음 접속하면 튜토리얼 말풍선이 끊겼습니다. 첫 화면과 캐시 설치가 동시에 리소스를 요청해, 서비스 워커가 필수 파일을 하나씩 캐시에 넣도록 바꿨습니다.
- **저장과 복구** · 게임 규칙은 공통 코드에 두고 플랫폼별 동작은 어댑터로 분리했습니다. 업데이트 때는 기존 이용자가 이어서 플레이할 수 있는지도 확인합니다.
- **결제와 광고 보상** · 같은 주문을 다시 요청하면 기존 지급 기록을 돌려주고, 광고를 닫은 뒤 늦게 도착한 보상 신호도 한 번만 처리하도록 설계했습니다.

[게임 소개](https://antonystudio.kr/games/ant-investor/) · [앤토니 스튜디오](https://antonystudio.kr)

<details>
<summary>결제 동시성, 광고 보상과 첫 실행 검증</summary>

- **동시 주문** · 서로 다른 주문이 같은 잔액을 기준으로 계산될 수 있어 PostgreSQL 트랜잭션에서 계정 행을 `FOR UPDATE`로 잠갔습니다. 기존 주문은 기록을 반환하고, 새 주문은 저장 버전과 미확인 지급 여부를 검사합니다.
- **응답 유실** · 보상과 영수증을 단말에 함께 저장했습니다. 서버 응답이 끊겨도 영수증이 일치하면 확인 요청만 다시 보내 그동안의 플레이 기록을 유지합니다.
- **광고 이벤트** · 광고 닫힘과 보상 획득을 구분했습니다. 닫힘이 먼저 오면 보상 신호를 잠시 기다리고, 같은 재생에서 신호가 반복돼도 보상 함수는 한 번만 호출합니다.
- **로컬 검증** · v777 기준으로 PostgreSQL 연결 두 개에서 같은 주문을 동시에 요청해 두 호출이 같은 기록을 반환하는지 확인했습니다. 별도로 결제 복구 18개와 광고 관련 56개 테스트가 통과했습니다.

**첫 실행과 회귀 검사**

- 튜토리얼 문장 중복 출력, 이미지 로딩과 첫 플레이의 경합, PC와 모바일 화면 충돌을 재현해 고치고 회귀 검사 기록을 남겼습니다.
- 캐시가 비어 있는 첫 실행과 이미 파일이 저장된 재방문을 구분했습니다. 루트 주소와 index.html이 같은 문서를 가리켜 설치 목록에는 index.html만 남겼습니다.

</details>

### 🧩 개미 시리즈 제작 파이프라인

**합쳐라 개미왕 · 찾아라 개미짝꿍 · 개미 건물주 키우기 · 터져라 개미 팡팡**

네 게임의 규칙은 달라도, 결제 후 보상을 받지 못했을 때 복구하는 문제는 공통입니다. 같은 문제를 네 곳에서 따로 고치지 않도록 저장·광고·결제 복구·랭킹 코드를 공유하고, 게임 규칙과 화면은 각각 분리했습니다.

게임 ID를 선택하면 해당 앱의 설정과 리소스로 토스 배포 파일을 만들고 검사합니다. 한 게임만 수정한 날에는 그 게임만 빌드하고, 공통 기능을 바꾼 날에는 네 게임을 함께 점검할 수 있습니다.

---

# Projects

<a id="dodal"></a>

## 1. 💉 백신알리미+ — 2026 GovTech 우수상

<sub>팀 도달(DODAL) · AI Tech Lead(CTO) · 2026 GovTech 우수상 · 강릉시 실증 MVP</sub>

부모님 예방접종을 **보호자, 부모님, 보건소가 함께** 챙기는 서비스입니다.

<p align="center">
  <img src="assets/portfolio/dodal-cover.jpg" alt="백신알리미+ 보호자, 부모님 앱과 보건소 대시보드" width="760"/>
</p>

![Public Data](https://img.shields.io/badge/위탁의료기관-74곳%20수집-0047BB?style=flat-square)
![HIRA](https://img.shields.io/badge/심평원%20API-74%2F74%20매칭-0047BB?style=flat-square)
![Eval](https://img.shields.io/badge/AI%20상담%20평가-33%2F33-238636?style=flat-square)

- **세 사용자, 세 화면:** 보호자, 부모님(큰 글씨와 음성), 보건소 화면을 각각 설계하고 혼자 구현했습니다.
- **데이터로 찾은 문제:** 공공데이터로 **미접종 어르신 8,443명**과 **접종 기관 없는 읍면 6곳**을 찾았습니다.
- **상담의 범위** · 예방접종 상담에서 근거가 없는 답변을 막기 위해 응급 상황과 판단을 거절할 질문을 먼저 구분했습니다. 상담 평가 33문항을 통과했습니다.

[![Live](https://img.shields.io/badge/▶%20Live-dodal--govtech.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://dodal-govtech.vercel.app)

<details>
<summary>보건소 대시보드, 병원 찾기, 구현 상세</summary>

<p align="center">
  <img src="assets/portfolio/dodal-health-center.jpg" alt="보건소 대시보드: 지역 분석, 대상자 관리, 안내 캠페인" width="760"/>
</p>
<p align="center">
  <img src="assets/portfolio/dodal-clinics.jpg" alt="강릉시 위탁의료기관 목록, 지도, 상세 화면" width="760"/>
</p>

- 강릉시보건소 위탁의료기관 74곳을 수집해 건강보험심사평가원 병원정보서비스 API로 좌표와 요양기호를 모두 매칭했습니다. 질병관리청 시군구 접종 통계로 미접종 규모를 계산했습니다.
- AI 상담은 응급 규칙 → 판단 거절 → 답변 은행 → BM25 검색 → Gemini 근거 답변 순서로 흐릅니다. 공개 서버에서는 체험 코드로 API 키를 보호합니다.
- 두 휴대폰이 한 가족으로 묶이도록 FastAPI 서버에 낙관적 버전 동기화와 웹 푸시를 붙였습니다.
- 기술: React, TypeScript, FastAPI, PostgreSQL, Gemini, 심평원과 질병관리청 공공데이터

</details>

---

<a id="gitory"></a>

## 2. 📇 Gitory

<sub>카카오테크캠퍼스 4기 경북대 1팀 · FE 리드 · 운영 서비스</sub>

GitHub 커밋과 PR을 **근거가 연결된 경험 카드**로 바꾸고, 공고 매칭과 자소서 초안까지 잇는 서비스입니다.

<p align="center">
  <img src="assets/portfolio/gitory-hero.png" alt="Gitory 소개: 경험 카드, 공고 매칭, 자소서" width="760"/>
</p>

![Status](https://img.shields.io/badge/Status-Live-238636?style=flat-square)
![Role](https://img.shields.io/badge/Role-FE%20Lead-1f6feb?style=flat-square)
![E2E](https://img.shields.io/badge/화면%20E2E-378개-8E75B2?style=flat-square)

- **네 걸음 흐름:** 저장소 고르기 → 경험 카드 → 공고 매칭 → 자소서로 이어지게 설계했습니다.
- **경험 카드의 근거** · 지원자가 초안을 직접 검토할 수 있도록 원본 커밋과 PR을 연결했습니다. 근거와 수치는 코드로 검사하고 빈칸이 남은 카드는 확정하지 않습니다.
- **FE 리드** · 서버 데이터는 TanStack Query로 관리하고, 화면이 예상한 형식과 다른 응답을 API 단계에서 잡기 위해 Zod로 검사했습니다. 라우팅과 샘플 모드, E2E도 맡았습니다.

[![Live](https://img.shields.io/badge/▶%20Live-gitory--prototypes.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://gitory-prototypes.vercel.app)
[![Repository](https://img.shields.io/badge/GitHub-ktc4--kyungpook--1-181717?style=for-the-badge&logo=github)](https://github.com/kakaotechcampus-4/ktc4-kyungpook-1)

<details>
<summary>흐름 화면, 경험 카드 초안, 품질 관리</summary>

<p align="center">
  <img src="assets/portfolio/gitory-flow.png" alt="저장소 고르기, 경험 카드, 공고 매칭, 자소서로 이어지는 네 걸음" width="760"/>
</p>
<p align="center">
  <img src="assets/portfolio/gitory-card-draft.gif" alt="경험 카드 초안이 근거 커밋과 함께 써지는 화면" width="760"/>
</p>

- 팀 전체로 화면 단위 테스트 약 1,800개, 화면 E2E 378개를 두고 CI 4개가 모두 통과해야 배포합니다. 배포 확인에 실패하면 자동으로 롤백합니다.
- 기술: React, TypeScript, TanStack Query, Spring Boot, FastAPI, Playwright

</details>

---

<a id="reqover"></a>

## 3. 🔧 Reqover — 2026 오픈소스 개발자대회 동상(에스코어)

<sub>Spring 요청별 실행 관계 분석 · 2인 오픈소스 팀 · 핵심 MVP 설계와 구현</sub>

“이 API 요청이 실제로 어떤 코드를 실행했을까?”에 답하는 도구입니다.

<p align="center">
  <img src="assets/portfolio/reqover-retest-map-current.png" alt="Reqover 0.4.2 대시보드: 공유 코드에서 다시 확인할 API 후보" width="680"/>
</p>

![Award](https://img.shields.io/badge/2026%20오픈소스%20개발자대회-동상-d4a72c?style=flat-square)
![Release](https://img.shields.io/badge/Release-v0.4.2-5B7CFA?style=flat-square)
![Maven Central](https://img.shields.io/badge/Maven%20Central-io.github.reqover--labs-c71a36?style=flat-square)
![Stars](https://img.shields.io/github/stars/reqover-labs/reqover?style=flat-square&label=Stars)

- **선택 기준** · 여러 요청이 같은 코드를 실행하면 전체 커버리지만으로는 어떤 요청이 그 코드를 거쳤는지 알기 어렵습니다. 초기 버전에서는 요청별로 메서드 진입을 기록하는 데 집중했습니다.
- **내 구현** · Java Agent와 ASM으로 메서드 진입을 요청별로 기록했습니다. 공통 코드를 고친 뒤 다시 확인할 API를 찾을 수 있도록 메서드에서 요청을 거꾸로 찾는 인덱스도 만들었습니다.
- **검증과 확장** · 별도 JVM에서 에이전트 동작을 확인했습니다. 팀은 이 기록을 오프라인 대시보드와 PR에 재확인할 API를 남기는 GitHub Action으로 확장했습니다.

[저장소](https://github.com/reqover-labs/reqover) · [2분 데모 영상](https://youtu.be/N62BEzVchSM) · [릴리스](https://github.com/reqover-labs/reqover/releases) · [JaCoCo 확장과 자체 계측을 비교한 기록](https://github.com/reqover-labs/reqover/blob/main/docs/14_jacoco_interop_decision.md)

<details>
<summary>요청 진단, 요청별 리포트, 구현 상세</summary>

<p align="center">
  <img src="assets/portfolio/reqover-request-diagnostics.png" alt="Reqover 요청 진단: 요청 통계와 한 요청이 실행한 코드" width="680"/>
</p>
<p align="center">
  <img src="assets/portfolio/reqover-request-report.png" alt="Reqover 요청별 실제 실행 메서드 리포트" width="680"/>
</p>

- **내 구현:** 요청별 실행 bucket과 probe 라우팅, ASM 메서드 진입 계측, `-javaagent` 패키징, API → 메서드 리포트와 코드 → API 역방향 인덱스, 별도 JVM 에이전트 검증과 데모.
- **팀의 확장:** Spring MVC/WebFlux 어댑터를 함께 개선했고, 팀은 JSON 내보내기, CLI `render`·`diff`·`impact`, GitHub Action, 0.4 대시보드(요청 진단, 녹화 비교, 테스트 초안)로 확장했습니다.
- **0.4.2:** 라이브러리는 Maven Central, 에이전트와 CLI는 GitHub Releases로 배포합니다. 요청별 상태와 지연 통계(p95), 녹화 비교, 관측 요청 기반 테스트 초안을 제공합니다.
- **범위:** 개발, QA, 스테이징용 초기 릴리스입니다. 줄과 분기 커버리지 도구(JaCoCo)와 함께 쓰도록 설계했습니다.

</details>

---

<a id="tugguard"></a>

## 4. ⚓ TUG GUARD

<sub>해양 안전 디지털 트윈 · Three.js · 비전 학습 데이터 · FastAPI</sub>

예인 시나리오를 3D로 재현하고, 학습 데이터 생성부터 비전 추론과 위험 판단까지 연결했습니다.

<p align="center">
  <img src="assets/portfolio/tugguard-live.png" alt="TUG GUARD Three.js 장면과 시연 조작 패널" width="680"/>
</p>

- **시뮬레이터:** 본선, 예인선, 예인줄을 조작하며 방향, 줄 길이, 속력, 시간대를 바꿔 재현합니다.
- **데이터 생성** · 영상 속 예인줄과 정답 위치가 일치하도록 같은 3D 장면에서 RGB 이미지와 픽셀 마스크, YOLO-Seg 라벨을 만들었습니다.
- **시간 동기화** · 줄이 처진 순간의 배 기울기를 함께 볼 수 있도록 24 FPS 영상과 100 Hz 합성 IMU를 같은 시계로 기록하고, 팀이 학습한 모델을 분석 서버에 연결했습니다.

[저장소](https://github.com/ShipTugging/tugboat-safety-twin) · [시뮬레이터](https://tugboat-safety-twin.vercel.app/)

<details>
<summary>학습 데이터, 추론 연동, 검증 상세</summary>

- **학습 데이터:** 예인줄 Sag 단계와 시점, 조명, 해상 조건을 바꿔 생성했습니다. 가려진 줄은 마스크에서 제외했습니다.
- **멀티모달 기록:** 하나의 시뮬레이션 시계로 24 FPS 영상과 100 Hz 합성 IMU를 기록하고 정합성을 검사했습니다.
- **AI 연동:** 팀이 학습한 예인줄 분할 모델을 FastAPI 분석 서버에 연결해 마스크 품질, 줄 처짐, 영상 각도와 IMU 횡경사로 경보 상태를 계산했습니다.
- **범위:** 모델 학습과 평가는 팀 작업이며, 실선 사고 데이터로 검증한 안전 인증 시스템은 아닙니다.

</details>

---

<a id="members"></a>

## 5. 🏥 Members Clinic — 첫 웹사이트에서 운영 서비스까지

<sub>1인 기획, 디자인, 개발, 운영 · Next.js 재구축</sub>

웹을 시작하게 만든 병원 홈페이지를 직접 제안해 만들고, 수년간 운영하며 다시 만들었습니다.

<p align="center">
  <img src="assets/portfolio/members-home-20261009-final.png" alt="Members Clinic 홈페이지: 전화상담, 카톡상담, 언어 선택" width="680"/>
</p>

| 지표 | 기존 | Next.js 운영 버전 |
| --- | :---: | :---: |
| 전송 용량 | 10,420KB | **2,567KB** (약 75% 감소) |
| SEO | 92 | **100** |

- **우선순위:** 복잡한 예약 기능보다 검색되는 콘텐츠, 상담 접근성, 낮은 운영 부담을 먼저 골랐습니다.
- **측정 결과** · 검색 노출을 위해 메타데이터와 사이트맵, 구조화 데이터를 적용했습니다. 같은 Lighthouse 설정에서 전송량은 약 75% 줄었지만 LCP는 **1.6초에서 2.2초**로 늘었습니다.

[![Live](https://img.shields.io/badge/▶%20Live-membersclinic.com-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://membersclinic.com)

<details>
<summary>측정 상세와 기술</summary>

| 지표 | 기존 HTML/CSS/JS | Next.js 운영 버전 | 변화 |
| --- | :---: | :---: | :---: |
| 총 전송 용량 | 10,420KB | **2,567KB** | 약 75% 감소 |
| SEO | 92 | **100** | +8 |
| Performance | **94** | 89 | −5 |
| LCP | **1.6초** | 2.2초 | +0.6초 |

두 버전을 같은 Lighthouse 데스크톱 프리셋으로 비교했습니다. 다음 점검 대상은 가장 큰 콘텐츠의 요청 시작 시점과 렌더링 지연입니다.<br/>
기술: Next.js 16, React 19, TypeScript, Tailwind CSS 4

</details>

---

## 6. 🛍️ MERCI — JSP와 Servlet으로 만든 쇼핑몰

<sub>백엔드 기본기 · 주문 트랜잭션 · 최우수 평가와 장학금</sub>

<p align="center">
  <img src="assets/portfolio/merci-main.png" alt="MERCI 쇼핑몰 메인 화면" width="680"/>
</p>

- **처음부터 끝까지:** 상품, 장바구니, PG 테스트 결제, 카카오 로그인, 관리자 기능까지 커머스 흐름을 완성했습니다.
- **주문 정합성** · 재고 차감에 실패했을 때 주문만 남지 않도록 주문 생성과 재고 차감을 한 트랜잭션으로 묶었습니다.
- **결과:** Java 2,127줄, JSP 56개 규모로 완성해 **최우수 평가와 장학금**을 받았습니다.

<details>
<summary>상품 상세, 주문 화면, 구현 상세</summary>

<p align="center">
  <img src="assets/portfolio/merci-detail.png" alt="MERCI 상품 상세 화면" width="680"/>
</p>
<p align="center">
  <img src="assets/portfolio/merci-cart.png" alt="MERCI 장바구니와 주문 화면" width="680"/>
</p>

- JSP, Servlet, JDBC, MySQL로 요청, 세션, 인증과 DB 반영 흐름을 직접 구현했습니다.
- 실패하면 rollback하고, `WHERE stock >= ?` 조건으로 초과 판매를 차단했습니다.
- DAO 9개, 모델 10개, 처리 컨트롤러 22개.

</details>

---

<a id="groove"></a>

## 7. 🎪 GROOVE — 경북대 6개 단과대학 연합축제

<sub>기획 참여 · 주막 지도와 QR 주문 백엔드 · 2026.10.01–10.02</sub>

직접 주막을 운영하며 본 병목을 **QR 주문과 입금 확인 흐름**으로 바꿨습니다.

<p align="center">
  <img src="assets/portfolio/groove-home-20261007.png" alt="GROOVE 공개 홈페이지 메인" width="680"/>
</p>

- **현장에서 찾은 문제:** 손님이 입금 화면을 보여주고 직원이 테이블을 돌던 흐름이 병목이었습니다.
- **주문 처리** · 손님이 QR로 주문하고 입금자명을 제출하면 관리자가 확인하는 흐름을 만들었습니다. 응답이 늦어 손님이 두 번 눌러도 같은 멱등 키에는 최초 주문 결과를 돌려줍니다.
- **규모:** 참여 단과대학 재학생 8,937명, 주막 22곳의 지도와 주문 API를 만들었습니다.

[축제 웹사이트](https://chcse.knu.ac.kr/groove/) · [팀 프론트엔드 저장소](https://github.com/groove-festival/groove-client)

<details>
<summary>주문 정합성, 운영 경험, 검증 상세</summary>

- **운영 경험:** 컴퓨터학부 주막 운영 인원 39명과 메뉴, 가격, 매출, 주방과 서빙 동선을 함께 관리했습니다. 전적 대학에서 3일간 총매출 약 1,700만 원의 주막 운영에 참여한 경험도 적용했습니다.
- **가격 변경** · 메뉴 가격이 바뀌어도 이전 주문을 그대로 확인할 수 있게 메뉴명과 금액을 주문에 함께 저장했습니다.
- **상태 정합성:** 입금자명 수정과 승인, 승인과 취소가 동시에 들어오는 상황을 조건부 UPDATE와 비관적 락으로 처리했습니다.
- **검증** · 병합 PR에서 전체 35개 테스트가 통과했습니다. 주막 관련 19개 시나리오에는 동시 요청 시 주문 한 건만 생성되는지, 입금자명 수정으로 승인 상태가 되돌아가지 않는지 확인하는 테스트가 포함됩니다. 당시 검증 환경은 H2였습니다.
- **범위:** 메인 화면을 포함한 프론트엔드는 팀 결과물입니다. 8,937명은 재학생 규모이며 실제 이용자 수가 아닙니다. 출처: [경북대학교 2026 통계연보](https://ir.knu.ac.kr/state/report.php?isc_no=2081&isg_no=54)

</details>

---

## 8. 🏎️ AWS DeepRacer — Physical AI 경진대회 최우수상

<sub>강화학습 전략 · 보상 함수 · 실차 튜닝</sub>

<p align="center">
  <img height="400" alt="AWS DeepRacer 실차" src="https://github.com/user-attachments/assets/e5486543-3981-4915-a043-5770d9361fc0" />
</p>

- **빠른 검증:** 가설 10개, 모델 약 50개를 병렬로 돌려 학습 병목을 줄였습니다.
- **실차 비교** · 시뮬레이터 평균 7.473초였던 좌표 기반 모델은 실차에서 트랙을 벗어났습니다. 평균 9.698초였던 중앙선 추종 모델은 안정적으로 완주했습니다.
- **최종 선택** · 실차 완주를 우선해 중앙선 추종과 구간별 속도 제어를 적용했고, **경북대 × 전남대 Physical AI 경진대회 최우수상**을 받았습니다.

[![Repository](https://img.shields.io/badge/GitHub-DeepRacer%20기록-181717?style=for-the-badge&logo=github)](https://github.com/TaeHuiKKIM/deepracer-physical-ai)

---

<a id="kb"></a>

## 9. 🛡️ KB 안심보이스 — 시니어 금융 Agentic AI

<sub>2026 KB AI Challenge · 팀 프로젝트</sub>

<p align="center">
  <img width="680" alt="KB 안심보이스 화면" src="https://github.com/user-attachments/assets/4ae8d9ff-d05b-4a2b-b41e-f4497555bf0c" />
</p>

- **누구를 위해:** 시니어가 말과 글로 금융 업무를 요청하는 에이전트입니다.
- **권한 분리** · 사용자의 말을 잘못 해석해도 곧바로 거래가 실행되지 않도록 LLM은 요청 해석과 설명을 맡고, 서버가 실행 조건을 검사합니다.
- **안전장치:** 중요한 거래는 사용자 규칙과 **일회용 승인 토큰**을 모두 통과해야 실행됩니다.

[공개 저장소와 구현 기록](https://github.com/TaeHuiKKIM/kb-ansimvoice)

---

## 10. 💼 CrossCheck — 공시 근거 대조 Agent

<sub>미래에셋증권 AI Festival · RiskTwin 기획의 구현 · HyperCLOVA X · NCP 배포</sub>

여러 공시를 찾아 비교하고 계산한 뒤, **모든 결론을 원문 근거와 다시 대조**하는 Agent입니다.

<p align="center">
  <img src="assets/portfolio/crosscheck-flow.png" alt="CrossCheck Agent 흐름도: 질문 이해, 공시 검색, 계산과 답변 생성, 근거 대조 검증" width="760"/>
</p>

- **계산과 근거** · 금액 계산은 코드에서 Decimal로 처리했습니다. 생성한 답변의 주장과 인용한 공시를 대조하고, 자료가 부족하면 확인할 수 없는 부분을 밝힙니다.
- **닫힌 데이터:** 주최 측 70개 기업 공시만 쓰고 웹과 실시간 공시는 쓰지 않습니다.
- **검증:** FastAPI 공개 API를 NCP에 배포했고 회귀 테스트 3,213개를 통과했습니다.

<details>
<summary>Agent 흐름 상세</summary>

- 질문 정책 → 기업과 기간 해석 → 결정론적 계획 → 필터 검색(SQLite FTS5) → 근거 충분성 확인 → 타입 계산(Decimal) → HCX-007 구조화 답변 → 주장과 인용 근거 대조 → 1회 제한 수정.
- 복합 질문은 Typed Evidence Execution Graph로 컴파일합니다.
- 7월에 기획한 RiskTwin(추천, 반대 검토, 적합성 판단, 근거 검증 4개 역할)을 공시 Agent로 직접 구현했습니다. 문제 정의부터 설계, 구현, 배포까지 맡았습니다.

</details>

---

<a id="medirole"></a>

## 11. 🩺 Medirole — AI 표준화환자 플랫폼

<sub>실시간 문진 · 자동 채점 · CODE-MEDI 해커톤 최우수상</sub>

의료인의 CPX(임상수행시험) 대비를 위한 AI 표준화환자입니다.

<p align="center">
  <img src="assets/portfolio/cpx-final-home.png" alt="Medirole 시나리오 대시보드" width="680"/>
</p>

- **실시간 문진:** FastAPI WebSocket으로 음성과 텍스트 문진을 구현했습니다.
- **진짜 시험처럼:** 정확히 질문해야 정보를 알려주는 환자와 12분 제한을 설계했습니다.
- **자동 채점** · 채점에 실패하더라도 12분간 나눈 문진을 잃지 않도록 대화 기록을 보존했습니다. 평가는 40개 체크리스트를 기준으로 진행합니다.

<details>
<summary>문진 화면과 평가 리포트</summary>

<p align="center">
  <img src="assets/portfolio/cpx-final-room.png" alt="Medirole 실시간 문진 화면" width="680"/>
</p>
<p align="center">
  <img src="assets/portfolio/cpx-final-report.png" alt="Medirole 자동 채점 리포트" width="680"/>
</p>

기술: React, FastAPI, WebSocket, Supabase, Gemini Structured Output, Docker

</details>

---

<a id="knu-town"></a>

## 12. 🏫 크누타운 & Campus LAN Kit — 캠퍼스 멀티플레이와 로컬 통신

<sub>노트북 호스트 · HTTP POST / SSE · 브라우저 멀티플레이 · 오픈소스 MIT</sub>

같은 학교 Wi-Fi에서 친구와 만나고 공부하는 **캠퍼스 멀티플레이 게임**을 만들고, 통신 구조를 다른 프로젝트에서도 쓸 수 있는 **로컬 통신 키트**로 분리했습니다.

<p align="center">
  <img src="https://raw.githubusercontent.com/TaeHuiKKIM/knu-town-community/main/docs/images/plaza-game.webp" alt="크누타운 — 경북대 일청담 광장에서 만나는 두 참가자" width="760"/>
</p>

- **크누타운:** 이동·채팅·도서관 착석·공부 기록·옷장을 연결하고, 휴대폰과 노트북이 같은 방에서 플레이하도록 구현했습니다.
- **현장에서 해결:** 같은 Wi-Fi인데도 접속되지 않던 문제를 주소 대역과 호스트 방화벽 허용 범위로 나눠 확인했습니다. 교내 실험에서 팀원 3명의 통신을 확인했습니다.
- **Campus LAN Kit** · 다른 게임에서도 방과 세션을 재사용할 수 있도록 서버 코어에서 HTTP 처리를 분리했습니다. 외부 의존성 없이 Node.js로 실행합니다.
- **상태 동기화** · 행동은 POST로 받고 변경 사항은 SSE로 보냅니다. 기본 80ms 동안 여러 번 움직여도 마지막 좌표만 보내고, 재접속하면 최신 상태를 바로 전달합니다. 채팅은 순서대로 남깁니다.

[크누타운 웹 광장](https://knu-direct-plaza.vercel.app/?mode=web) · [게임 저장소](https://github.com/TaeHuiKKIM/knu-town-community) · [로컬 통신 키트](https://github.com/TaeHuiKKIM/campus-lan-kit)

<details>
<summary>통신 구조와 검증 범위</summary>

- 키트의 `createHub`는 HTTP와 독립적으로 방·행동·구독을 처리하고, `createLanServer`가 JSON API와 SSE를 연결합니다. 방 격리, 입력·정원·빈도 제한, 입장 재시도와 세션 만료를 포함합니다.
- 크누타운은 별도 루프백 부하 검사에서 **모의 참가자 100명**의 입장·상태 전달·채팅과 만석 처리를 확인했습니다. 이는 현장 휴대폰 100대 검증과 구분합니다.
- 키트 공개판은 로컬 HTTP 클라이언트 3개와 데스크톱·모바일 브라우저로 이동·채팅·재접속을 확인했습니다. 교내망 실기기 재시험은 별도입니다.
- [교내망 실험과 부하 측정](https://github.com/TaeHuiKKIM/knu-town-community/blob/main/docs/network-research.md) · [키트 검증 기록](https://github.com/TaeHuiKKIM/campus-lan-kit/blob/main/docs/verification.md)

</details>

---

<a id="easyseqrun"></a>

## 13. 🖥️ EasySeqRun — 리눅스 명령어 실습 도구

<sub>시스템 프로그래밍 팀 프로젝트 · C11 · ncursesw · Ubuntu</sub>

명령어 이름을 몰라도 **한글로 할 일을 찾고, 마우스로 옵션을 골라 실행**할 수 있는 터미널 프로그램입니다. 실행 뒤에는 파일의 내용이 파이프를 거쳐 결과가 되기까지의 흐름을 그림으로 보여 줍니다.

<p align="center">
  <img src="assets/portfolio/easyseqrun-pipeline.jpg" alt="EasySeqRun에서 cat의 출력이 파이프를 거쳐 wc로 전달되어 6줄이 표시되는 실제 실행 화면" width="760"/>
</p>

- **한글 검색과 실행 전 확인:** 초성이나 일부 글자로 후보를 찾고, 파일을 바꾸는 명령은 실행 전 대상을 확인합니다.
- **파이프 시각화** · 앞 명령의 출력이 다음 명령의 입력이 되는 과정을 보여주기 위해 `fork`와 `execvp`로 명령을 실행하고 `pipe`와 `dup2`로 연결했습니다. 실행 기록에서 자식 프로세스의 PID와 종료 상태를 확인할 수 있습니다.

[GitHub 저장소](https://github.com/TaeHuiKKIM/EasySeqRun) · [시연 영상 · 2분 21초](https://youtu.be/nyVtx0SGIuE)

---

<a id="persona"></a>

## 14. Persona — 데카트론코리아 쇼핑몰 UX 점검

<p align="center">
  <img src="assets/portfolio/persona-decathlon-project-cover.png" alt="경북대학교와 데카트론코리아의 쇼핑몰 UX 점검 AI 에이전트 산학협력 발표 표지" width="390"/>
  <img src="assets/portfolio/persona-dashboard-decathlon.png" alt="Persona 대시보드의 데카트론 러닝화 탐색 경로 비교 화면" width="360"/>
</p>

경북대학교 × 데카트론코리아 산학협력에서 **쇼핑몰의 모바일 UX 개선 과제 발굴에 기여했습니다.** AI 페르소나로 구매 경로를 점검하는 도구를 개발하고, 실제 쇼핑몰에서 상담 위젯이 가격 필터 적용 버튼을 가리는 문제를 재현해 위젯 위치 조정과 재검증 방법을 제안했습니다.

- 모바일 과업의 한글 검색과 터치 조작을 개선하고, 화면 캡처와 클릭·이동 기록에서 개선 카드를 만들 수 있도록 대시보드를 개발했습니다.
- 에이전트의 화면 요소 추출과 기억 중요도 산정을 코드로 처리해 합성 상점 실험에서 **실행당 추정 API 비용을 55.3% 줄였습니다**.
- 사람과 AI의 탐색 경로, UX 문제 탐지 결과와 비용 비교를 팀 기술백서와 발표자료에 정리했습니다.

**기술** `React` `TypeScript` `Python` `Playwright`

---

<details>
<summary><strong>📦 More Products & Experiments</strong></summary>

<br/>

| 프로젝트 | 무엇을 | 기술 |
| --- | --- | --- |
| **🧭 Agent SEO Kit** | SEO 점검, 승인된 수정, 근거 기반 재검증을 분리 | Codex, Claude Code Agent Skills |
| **🗓️ 시간모아** | 로그인 없이 링크로 일정을 모으고 가능한 시간을 추천 | Next.js, Supabase |
| **📄 ReadmePDF** | 파일을 서버에 보내지 않고 브라우저에서 Markdown, PDF 처리 | Next.js, pdf-lib |
| **💤 Free-Tier Sleep** | 12일 해커톤 메타픽션 게임 | Unity, C# |
| **🧹 Photo Sweep** | 사진을 서버에 보내지 않는 Android 정리 앱 | Expo, React Native |
| **🎥 Virtual Face Cam** | OBS 기반 크로스플랫폼, macOS 네이티브 카메라 확장 | Python, SwiftUI |

[ReadmePDF](https://web-readme-pdf-free-mrgf3o4gbe0b862a.sel3.cloudtype.app/) · [Virtual Face Cam](https://github.com/TaeHuiKKIM/virtual-face-cam) · [Virtual Face Cam for macOS](https://github.com/TaeHuiKKIM/virtual-face-cam-mac)

</details>

---

## Tech Stack

| Area | Tools |
| --- | --- |
| **Product & Web** | TypeScript, React, Next.js, Tailwind CSS, Vite |
| **Backend & AI** | Python, FastAPI, Java, Spring Boot, Structured Output, WebSocket |
| **Data** | PostgreSQL, MySQL, SQLite, Supabase |
| **Ship & Test** | Vercel, Docker, GitHub Actions, Playwright, Vitest, Pytest |
| **More** | React Native, Expo, Unity, Three.js, SwiftUI |

## Awards

<p align="center">
  <img src="assets/portfolio/kakaotech-ideathon-award.png" alt="카카오테크캠퍼스 아이디어톤 우수상" height="360"/>
</p>

- 🏅 **2026 GovTech 우수상** — 백신알리미+ · 팀 도달(DODAL)
- 🥉 **2026 오픈소스 개발자대회 동상(에스코어)** — Reqover<br/><sub>과학기술정보통신부 주최, 정보통신산업진흥원 주관</sub>
- 🏆 **2026 Physical AI 경진대회 최우수상** — AWS DeepRacer<br/><sub>경북대 × 전남대</sub>
- 🏆 **2026 CODE-MEDI 의료 AI, SW 융합 해커톤 최우수상** — Medirole<br/><sub>대한민국의학한림원</sub>
- 🏅 **2026 카카오테크캠퍼스 아이디어톤 우수상**
- 🏅 **2026 해달 해커톤 인기상**<br/><sub>경북대 IT대학 학술동아리 해달</sub>
- 🏅 **2025 TU 소프트웨어 경진대회 장려상**, **2025 시흥실록지리지 장려상**<br/><sub>한국공학대학교</sub>
- 🎓 백엔드 프로젝트 **최우수 평가와 장학금** — MERCI

## Activities

- **대구광역시 대학생 파견단, 중국 청두 미래산업 연수** · 대구 12개 대학 24명 선발 · 2026.11
- 카카오테크캠퍼스 4기 · IT 프로그래밍 동아리 해달
- 프로젝트마다 `docs/`에 기획, 설계, 문제 해결, 검증 근거를 남깁니다 → [kakaotech-learning-log](https://github.com/TaeHuiKKIM/kakaotech-learning-log)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/taehui-kim-930713412/)
[![Velog](https://img.shields.io/badge/Velog-20C997?style=for-the-badge&logo=velog&logoColor=white)](https://velog.io/@kt_gml/posts)
[![Solved.ac](https://img.shields.io/badge/Solved.ac-00C73C?style=for-the-badge)](https://solved.ac/1043tae/)
[![Email](https://img.shields.io/badge/tae1043@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tae1043@gmail.com)
