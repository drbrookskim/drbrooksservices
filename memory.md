# Dr. Brooks Services — Project Memory & Session History

> **운영 원칙:** 세션을 종료하거나 주요 작업을 마칠 때 항상 당일의 작업 내역, 주요 결정 사항, 배포 상태를 본 `memory.md`에 기록하고 업데이트합니다.

---

## 1. 프로젝트 개요 (Project Summary)
- **프로젝트명:** Dr. Brooks Services Hub
- **목적:** Dr. Brooks Kim이 개발한 14개 웹 애플리케이션 및 서비스를 모던하고 인터랙티브한 UI(인덱스 리스트 뷰 및 그리드 뷰)로 제공하는 포털
- **호스팅 및 인프라:**
  - **GitHub 저장소:** [`https://github.com/drbrookskim/drbrooksservices.git`](https://github.com/drbrookskim/drbrooksservices.git)
  - **GitHub Pages (실제 운영):** [https://drbrookskim.github.io/drbrooksservices/](https://drbrookskim.github.io/drbrooksservices/)
  - **참고:** [https://drbrooks.pages.dev/](https://drbrooks.pages.dev/)는 Dr. Brooks 개인 포털 루트이므로 `wrangler pages deploy --project-name=drbrooks` 실행 시 덮어쓰지 않도록 주의

---

## 2. 14개 서비스 목록 (최신 역순 정렬: #14 → #01)

| 순번 | ID | 서비스명 | 카테고리 | 주요 기술 스택 | 배포 URL |
|:---:|:---:|:---|:---|:---|:---|
| 1 | **#14** | **CoBTS (BeanVoyage)** | 스페셜티 커피 & 큐레이션 | Vanilla JS, Interactive SVG, Canvas 3D, Paperlogy UI | [`drbrookskim.github.io/beanvoyage`](https://drbrookskim.github.io/beanvoyage/) |
| 2 | **#13** | **EpochWave** | 역사 & 시장 파동 | Cloudflare Pages/Workers, Time Circuits, Canvas Chart | [`epochwave.pages.dev`](https://epochwave.pages.dev/) |
| 3 | **#12** | **Dr. Brooks Money & Knowledge Report** | 산업 리포트 아카이브 | Cloudflare Pages, GitHub API, HTML Signal Viewer | [`drbrookskim.github.io/moneyreport`](https://drbrookskim.github.io/moneyreport/) |
| 3 | **#11** | **NOSTOS: Buy the Dip** | 전략 시뮬레이션 | Chart.js, Chart.js Zoom, FontAwesome 6 | [`drbrookskim.github.io/buythedip`](https://drbrookskim.github.io/buythedip/) |
| 4 | **#10** | **Chart Deep Dive** | 차트 기술적 분석 | Next.js 14, Turbopack, Canvas Chart | [`chartdeepdive.vercel.app`](https://chartdeepdive.vercel.app/) |
| 5 | **#09** | **NELCOME.md (SkillBoard)** | 에이전트 스킬 & 툴킷 | JSZip, Space Grotesk, Vanilla JS | [`drbrookskim.github.io/skillboard`](https://drbrookskim.github.io/skillboard/) |
| 6 | **#08** | **gitmark** | 개발자 툴 & 북마크 | PWA, Supabase JS, Tabler Icons | [`drbrookskim.github.io/gitmark`](https://drbrookskim.github.io/gitmark/) |
| 7 | **#07** | **PITL** | 기획 & 생산성 | Starbucks Design System, Marked.js | [`drbrookskim.github.io/pitl`](https://drbrookskim.github.io/pitl/) |
| 8 | **#06** | **Signnith News Finder** | AI 뉴스 & 검색 | Vite, ES Modules, AI Integration | [`drbrookskim.github.io/newsfinder`](https://drbrookskim.github.io/newsfinder/) |
| 9 | **#05** | **Dr. Brooks Thoughts** | 지식 그래프 & 아카이브 | Vis.js Network, Marked.js, Canvas Particles | [`drbrookskim.github.io/thoughts`](https://drbrookskim.github.io/thoughts/) |
| 10 | **#04** | **EquiSense** | 주식 심층 분석 | Next.js, Turbopack, Tailwind CSS | [`drbrookskim.github.io/equisense`](https://drbrookskim.github.io/equisense/) |
| 11 | **#03** | **SIGNNITH** | 시장 인텔리전스 | Supabase, Chart.js, D3.js | [`drbrookskim.github.io/signnith`](https://drbrookskim.github.io/signnith/) |
| 12 | **#02** | **오늘의 위스키** | 라이프스타일 & AI | React 18, Tailwind CSS, Lucide Icons | [`drbrookskim.github.io/todayswhisky`](https://drbrookskim.github.io/todayswhisky/) |
| 13 | **#01** | **환율 NOW** | 금융 & 통화 | JavaScript, Chart.js, PWA | [`drbrookskim.github.io/exchangenow`](https://drbrookskim.github.io/exchangenow/) |

---

## 3. 핵심 아키텍처 및 디자인 시스템
1. **타이포그래피:** 영문 `Inter`, 한글 `Noto Sans KR`, 고정폭 `JetBrains Mono`
2. **다크/라이트 듀얼 글래스모피즘 테마:**
   - **라이트 모드 (`data-theme="light"`):**
     - 배경: `#f8fafc` (깨끗한 애플 스타일 라이트 캔버스)
     - 카드: `rgba(255, 255, 255, 0.82)` (화사한 화이트 글래스)
     - 텍스트: `--text-primary: #0f172a`, `--card-text-desc: #334155` (또렷한 고대비 슬레이트)
   - **다크 모드 (`data-theme="dark"`):**
     - 배경: `#080c14` (딥 스페이스 네이비/블랙)
     - 카드: `rgba(18, 24, 38, 0.72)` (고급스러운 다크 글래스)
     - 텍스트: `--text-primary: #f8fafc` (부드럽고 선명한 화이트)
   - **카드 호버/선택 인터랙션:** 서비스 고유 시그니처 그라데이션으로 부드럽게 전환되며, 내부 텍스트 및 런치 버튼이 고대비로 자동 전환
3. **캐시 버스팅 (Cache Busting):**
   - 브라우저 및 CDN 캐시 잔류 방지를 위해 `style.css?v=...`, `app.js?v=...`, `services.json?v=...` 버전 쿼리 파라미터 적용
4. **배포 파이프라인:**
   - GitHub 저장소 푸시 + Wrangler CLI(`wrangler pages deploy`) 직접 배포를 병행하여 즉각적인 엣지 배포 보장

---

## 4. 작업 세션 히스토리 (Work Log)

### [2026-12-26] 14번째 서비스 CoBTS (BeanVoyage) 신규 연동 & 전방위 동기화
- **CoBTS (BeanVoyage) (#14) 카탈로그 데이터셋 추가:**
  - `services.json`, `app.js`(`DEFAULT_SERVICES`), `about.html`(`RAW_SERVICES` 3D 행성 `roast_ember` 노드)에 Release #14 신규 등록.
  - 서비스 정보: `https://drbrookskim.github.io/beanvoyage/`, 4대 향미 다이얼(산미·단맛·바디·고소함) 기반 15개 원산지 매칭, 블렌드 조합 스튜디오, 생두 가공·8단계 로스팅 열분해, 공식 원두 감정서(Dossier).
  - 테마 컬러 `#F25533` (Flame Orange), 아이콘 `fa-solid fa-mug-hot`, 카테고리 `lifestyle`.
- **포털 및 문서 동기화:**
  - `index.html`, `about.html` 카운트 `13` → `14` 갱신 및 캐시 버스팅 `?v=20261226_01` 적용.
  - `README.md`, `CLAUDE.md`, `memory.md` 최신 서비스 목록 및 이력 반영.

### [2026-12-25] drbrooks.pages.dev 에디토리얼 2컬럼 UX 레이아웃 적용 & GitHub Pages 반영
- **UX 레이아웃 전면 개편 (`7e814ca`):**
  - `https://drbrooks.pages.dev/`의 **Warm Paper (`#fafaf8`) / Carbon Dark (`#0c0c0e`) 에디토리얼 2컬럼 UX** 적용.
  - 좌측 스티키 사이드바(아이덴티티, 2×2 핵심 지표 `13 / 7 / 2026 / ∞`, 카테고리 필터, 카운터, 리스트/그리드 토글) + 우측 인덱스 리스트(`13`→`01`) 및 2컬럼 플랫 그리드 구현.
  - `index.html`, `style.css`, `app.js` 갱신 및 캐시 버스팅 `?v=20261225_01` 적용.
  - 행/카드 본문 클릭 시 상세 모달 오픈, 모바일 바텀 시트 모달(`<=640px`), 초기 테마 플리커 방지 스크립트 및 `aria-label` 실시간 동기화 반영.
- **배포 및 검증:**
  - `https://drbrooks.pages.dev/` 루트 포털 덮어쓰기 방지를 위해 Cloudflare Pages(`drbrooks`) 직접 배포를 중단하고, 실제 운영 URL이 `https://drbrookskim.github.io/drbrooksservices/`임을 확인.
  - GitHub `main` 푸시 후 라이브 사이트(`1440×900`)에서 HTTP `200`, 13개 역순 렌더링, 폰트·아이콘 로딩, 콘솔 에러 0건 확인.
  - `CLAUDE.md`, `memory.md`에 운영 URL 및 디자인 스펙 최신화.

### [2026-09-17] Dr. Brooks Money & Knowledge Report (#12) 타이틀 변경 반영 및 포털 동기화
- **서비스 타이틀 갱신:**
  - `https://drbrooks-moneyreport.pages.dev/`의 실제 운영 변경사항에 맞춰 타이틀을 `Dr. Brooks Money Report`에서 `Dr. Brooks Money & Knowledge Report`로 전면 업데이트.
  - `services.json`, `app.js`(`DEFAULT_SERVICES` 내장 폴백 포함), `_workspace/01_curated_services.json`, `_workspace/02_qa_verification_report.md` 동기화.
- **포털 UI 및 소개 페이지 동기화:**
  - `about.html`의 3D 진화 궤적 노드 #12 및 STAGE 03 설명 문구 최신화.
  - `index.html` 및 `app.js` 캐시 버스팅 파라미터(`v=20260917_01`) 적용.
- **문서 및 하네스 관리:**
  - `README.md`, `CLAUDE.md`, `memory.md` 최신 서비스명 반영.

### [2026-09-16] 13번째 서비스 EpochWave (에포크웨이브) 허브 신규 연동 & 전방위 동기화
- **EpochWave (#13) 카탈로그 데이터셋 추가:**
  - `services.json`, `app.js`(임베디드 폴백 `DEFAULT_SERVICES`), `_workspace/01_curated_services.json`에 Release #13 신규 추가.
  - 서비스 정보: `https://epochwave.pages.dev/`, 1955~2026년 70년간의 현대사 48개 대사건과 한·미 4대 증시(코스피·코스닥·나스닥·다우) 역사적 파동 시계열 아카이브.
  - 테마 컬러 `#f97316` (타임서킷 앰비언트 오렌지/선셋 레드 그라데이션) 및 아이콘 `fa-solid fa-clock-rotate-left` 배정.
- **포털 UI 및 필터 엔진 최적화:**
  - `index.html` 초기 카운터 13개 갱신 및 캐시 버스팅 파라미터(`v=20260916_01`) 적용.
  - `app.js`의 카테고리 필터링 엔진에서 `market`(시장/시그널), `stock`(주식/차트분석), `knowledge`(지식/아카이브) 전방위 탐색 지원.
- **About 페이지 및 3D 우주 궤도 동기화:**
  - `about.html`의 3D 행성 궤도 캔버스에 13번째 행성(`solar_chronos`) 및 HUD 툴팁 실시간 연동 완료.
  - 에볼루션 단계 및 통계 지표(13 + ∞) 갱신.

### [2026-08-25] 'About Dr. Brooks Services' 버튼 연동, 타일별 앰비언트 그라데이션 & 슬로우 모션 구축
- **상단 헤더 'About Dr. Brooks Services' 버튼 추가:**
  - 상단 헤더 우측(`.header-actions`)에 알약형 글래스 버튼(`btn-about-service`)을 배치하고, 심층 분석 인터랙티브 문서(`drbrooks_pages_dev_in_depth.html`)를 `target="_blank"`로 연결.
  - 소형 모바일 뷰포트(580px 이하)에서는 아이콘 버튼으로 자동 반응형 전환되도록 CSS 최적화.
- **타일별 앰비언트 컬러 그라데이션 시스템 구축:**
  - 12개 서비스 카드 상단에 각각의 고유 그라데이션 액센트 바(`::before`) 및 12s 주기 순환 애니메이션(`cardGradientFlow`) 적용.
  - 카드 배경에 8~16% 투명도의 은은한 앰비언트 오로라 그라데이션 레이어(`::after`)를 기본 적용하여 각 타일의 고유 컬러 아이덴티티 시각화.
  - 아이콘 박스(`.card-icon-box`)에도 10초 주기로 부드럽게 흐르는 그라데이션 애니메이션 적용.
- **시네마틱 슬로우 모션(0.85s / 12~14s) 템포 튜닝:**
  - `--spring-slow: 0.85s cubic-bezier(0.16, 1, 0.3, 1)` 토큰을 정의하여 카드 호버/리셋, 그림자 확장, 타이포그래피 및 배지 색상 전환에 적용.
  - 마우스 오버 시 급격한 전환 대신 0.85초 동안 스며들듯 차오르고, 마우스 아웃 시에도 우아하고 여유롭게 복귀하도록 튜닝.
- **실제 브라우저 렌더링 검증 및 저장:**
  - Headless Chrome 렌더링 스크린샷 캡처 및 DOM/CSS 구문 무결성 검증 완료, Git 커밋/푸시 반영.

### [2026-08-21 (2차)] 브라우저 스크롤 렌더링 분석 및 원복(Rollback) 동기화
- **브라우저별 스크롤 엔진 분석:** macOS Safari(Core Animation/Metal 직결 및 네이티브 관성 물리 엔진)와 Chrome(Chromium Blink/Skia 합성 스레드) 간 백드롭 블러 및 GPU 래스터화 파이프라인 차이 심층 분석.
- **클린 롤백 및 배포:** 사용자 요청에 따라 실험적 변경 사항을 이전 안정 상태로 100% 원복(`bc6098f`)하고 GitHub 푸시 및 Cloudflare Pages 라이브 동기화 완료.

### [2026-08-21 (1차)] 서비스 역순 정렬, 다크/라이트 테마 최적화 & Wrangler 즉각 배포
- **서비스 역순 재배치:** `services.json` 및 `app.js` 내장 카탈로그를 Release #12부터 #01까지 역순 정렬하고 런타임 내림차순 정렬 로직 적용.
- **다크/라이트 테마 리팩터링:** 라이트 모드(화이트 글래스 + 고대비 다크 텍스트) 및 다크 모드(다크 글래스 + 앰비언트 글로우)의 시각적 명도 대비와 가독성 극대화.
- **캐시 버스팅 및 Wrangler 직접 배포:** `index.html`과 `app.js`에 버전 쿼리스트링(`?v=20260821_01`)을 적용하고 `npx wrangler pages deploy`를 통해 Cloudflare Pages에 즉시 반영.
- **운영 프로세스 수립:** 세션 종료 시 항상 `memory.md`를 기록하고 저장하는 세션 메모리 프로토콜 정의.

### [2026-08-20] Apple Fluid Interface & 폰트 시스템 구축
- **Apple Fluid Motion 적용:** 스프링 애니메이션(0.16, 1, 0.3, 1), 햅틱 터치 스케일링 피드백(0.96) 적용.
- **폰트 체계 확립:** 영문 Inter + 한글 Noto Sans KR + 고정폭 JetBrains Mono 폰트 스택 적용.
- **카드 타일 인터랙션 강화:** 상단 컬러바를 제거하고 마우스 호버 시 카드 전체가 시그니처 그라데이션으로 전환되는 인터랙티브 효과 구현.

### [2026-08-19] 하네스 구축 및 12개 서비스 론칭 쇼케이스
- **초기 서비스 허브 구축:** 12개 서비스 데이터 모델링(`services.json`), 타임라인/그리드 듀얼 뷰 모드 구현.
- **미니멀 UI 정제:** 불필요한 메타 텍스트 및 검색바 제거, 컨트롤 바 레이아웃 정돈.
- **인프라 연결:** GitHub 원격 저장소 및 Cloudflare Pages 최초 연동.
