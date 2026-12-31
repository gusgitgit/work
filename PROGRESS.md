# Project Progress — Work Knowledge Base

> 최종 업데이트: 2026-12-31 (`main` 기준)

## 1. 프로젝트 목적 및 현재 상태 (완료된 작업)

반도체 팹(Fab) 유틸리티·공조(HVAC), 내부 열교환기(IHX), 냉각탑 수자원 절감, 습공기선도(Psychrometrics) 및 관련 검증 문헌/특허를 통합 관리하는 **정적 웹 기반 엔지니어링 지식베이스 & 인터랙티브 계산기 대시보드** 구축 프로젝트입니다.

### 완료된 작업
- **통합 대시보드 (`index.html`)**: 전체 카드 클릭 이동 지원, IHX 탭(시뮬레이터/이론 포털) 분리, Tailwind `psy` 테마 컬러 복구, 상단 4대 핵심 지표 바 및 모듈 간 열수지 연동 구조(Engineering Synergy) 카드 추가.
- **내부 열교환기 시뮬레이터 & 입문 가이드 (`01_ihx/`)**:
  - `docs/theory.html` 전면 개편: 3대 아키텍처(액체⇄액체 SHX, 액체⇄가스 SLHX, 2단 플래시 탱크 Economizer) 시각 비교, 비열 비대칭($\Delta T_{\text{sh}} > \Delta T_{\text{sub}}$) 인터랙티브 슬라이더, Flash Gas 원리 및 $\text{COP}_s < 1/\Phi$ 판정 기준 정리.
  - `01_ihx/index.html` 열역학 정합성 교정: 3,100 RT 터보 칠러 표와 실시간 계산기 간 수치 모순 해결(플래시 탱크 질량/에너지 보존식 적용 $\rightarrow$ 1단 체적 용량 `+14.7-19.2%`, 순 COP `+6.8-11.1%` 일치), $39^\circ\text{C}$ 칠러 폐열 기반 $36.5^\circ\text{C}$ 제습제 재생 시 하절기 실내 배기(EA, $\omega_{\text{EA}} \approx 7.4\text{ g/kg}$) 스캐빈징 필수 조건 명시, 섹션 번호 체계 정비 및 비칠러 탭 컨트롤 패널 자동 숨김 처리.
- **반도체 팹 HVAC & ESG BM 포털 (`02_hvac_bm/`)**:
  - 5대 기술 필러(MAU/OAC, 초고효율 칠러/폐열회수, 냉각탑 수자원·증기포집, 신냉매/액침냉각, AI 예측제어) 통합 및 6대 글로벌 반도체 기업(Samsung, SK Hynix, TSMC, Intel, Micron, CXMT) 실증 아카이브 링크 복원 및 깨진 경로 수정.
  - `03_cooling_tower.html` 본문 보강: 정전식 백연 포집(MIT Infinite Cooling `US10350523B2`), 기체 수증기 응축(다공성 세라믹 분리막 TMC·하이브리드 응축), 반도체 공정 폐수(UPW RO Reject·CMP 슬러리) ZLD 보충수 전환 메커니즘 및 비교표 추가.
  - 전 기술 필러 문서의 출처·참고문헌 정합성 보강 및 모듈 간 교차 링크 연결.
- **검증 문헌·특허 아카이브 (`03_research_paper/`)**:
  - 가짜(Placeholder) DOI 및 특허 번호 16건 전량 폐기 후, 실존 교차 검증된 논문·특허 35건으로 교체(Domanski 1994, Klein 2000, Mota-Babiloni 2015, Velasco 2023, Zhou 2022, Damak 2018, Tsao 2010, Chien 2021, Wei 2017; 특허 `US10350523B2`, `US8817229B2`, `US20210320048A1`, `WO2008082026A1`).
  - 카테고리 필터·동적 카운트·상세 모달(`params`, `control_insight`, `takeaway`, BibTeX) 및 IHX 열역학 탭 추가.
- **모바일 최적화 전방향 습공기선도 계산기 (`04_psychrometrics/`)**:
  - 단일 탭 전방향 실시간 역산(건구온도 + 임의 상태량 수정 즉시 연동, 초기화 순서 에러 해결, `kcal/kg` 병기 및 단위 띄어쓰기 적용).
  - Chart.js 기반 실시간 습공기선도(`-10°C ~ 50°C`) 시각화, 반도체 팹 6대 표준 상태 프리셋, 활성 구속 조건 하이라이트, 기준점(State A) 고정 및 풍량(CMH) 기반 공조 프로세스 부하 해석기(전열/현열/잠열 kW·USRT, SHR, 시간당 제습/응축수량 $\text{kg/h}$, 선도 상 A→B 프로세스 벡터) 구현.

---

## 2. 핵심 설계 결정 사항 (아키텍처, 기술 스택, 제약 조건)

- **아키텍처 (Static No-Build SPA/MPA)**: 별도 백엔드나 번들러 없이 GitHub Pages / 로컬 브라우저에서 즉시 실행 가능한 순수 정적 HTML + Vanilla JS 구조 채택.
- **기술 스택**:
  - UI/스타일: Tailwind CSS (CDN), FontAwesome 6.4, Pretendard / JetBrains Mono, 다크 테마(`#090d16` / `#131d33`) 통일.
  - 수식·시각화·물성 계산: MathJax (`01_ihx/`), Chart.js (`04_psychrometrics/`), `psychrolib@1.1.1` SI 단위계 (`04_psychrometrics/`).
- **엔지니어링 및 검증 제약 조건**:
  - **Zero-Hallucination 원칙**: 모든 DOI, 특허 번호, 열역학 수치는 실존 문헌과 에너지/질량 보존식으로 교차 검증된 항목만 수록.
  - **모바일 우선(Mobile-First) UX**: 현장·모바일 열람 빈도가 높아 전체 카드 클릭, 즉시 반응형 입력(Calculate 버튼 제거), 유효 범위 이탈 시 Red Error 상태 즉시 피드백 구조 유지.
  - **문서 내 수식 표현**: MathJax가 로드되지 않는 BM 페이지(`02_hvac_bm/docs/*.html`)에서는 원시 LaTeX 기호(`$...$`) 대신 HTML `<sub>`/`<sup>` 및 유니코드 기호 사용.

---

## 3. 주요 파일 및 역할

| 경로 | 역할 |
|---|---|
| `index.html` | 전체 5개 모듈 진입점, 4대 핵심 지표 바 및 모듈 간 열수지 연동 구조 요약 |
| `01_ihx/index.html` | 300 RT 칠러·3,100 RT 터보 이코노마이저·CrecoPlus 제습기 통합 열역학 시뮬레이터 |
| `01_ihx/docs/theory.html` | 비전공자·실무자용 IHX 3대 아키텍처 시각화 및 비열 비대칭 인터랙티브 입문 가이드 |
| `02_hvac_bm/index.html` | 반도체 팹 5대 HVAC 기술 필러 및 6대 글로벌 기업 BM 아카이브 허브 |
| `02_hvac_bm/docs/01_mau_oac.html` | 고효율 외조기(MAU/OAC), LD-DOAS 및 EA 스캐빈징 저온 재생 조건 분석 |
| `02_hvac_bm/docs/02_chiller.html` | 초고효율 원심식 칠러, 폐열 회수(Heat Recovery) 및 AI 칠러 제어 BM |
| `02_hvac_bm/docs/03_cooling_tower.html` | 냉각탑 정전식 백연 포집, TMC 기체 수증기 응축, UPW/CMP 폐수 ZLD 재이용 분석 |
| `02_hvac_bm/docs/04_refrigerants.html` | Low-GWP HFO 냉매의 열역학적 딜레마(IHX 보완) 및 2상 액침 냉각 분석 |
| `02_hvac_bm/docs/05_ai_control.html` | Deep RL / PINN, MES-OT 피드포워드 연동, Cloud-Edge 디지털 트윈 제어 BM |
| `02_hvac_bm/docs/archive/*.html` | 6대 기업(`samsung`, `sk_hynix`, `tsmc`, `intel`, `micron`, `cxmt`) 개별 HVAC·ESG 실증 문서 |
| `03_research_paper/index.html` | 검증 논문·특허 35건 필터/검색 포털, DOAS 설계 청사진, 이온액체 벤치마크, IHX 판정 탭 |
| `04_psychrometrics/index.html` | 전방향 습공기선도 실시간 역산 계산기, 6대 팹 프리셋, A→B 공조 부하·응축수 해석기 |
| `.gitignore` | `.env`, 키/인증서, OS/Python 캐시 등 민감·임시 파일 스테이징 방지 규칙 |

---

## 4. 미해결 이슈 및 주의사항

- **루트 디렉터리 레거시 일회성 스크립트 잔존**: 이전 자동 패치 과정에서 생성된 약 20개의 `.py` 스크립트(`add_papers.py`, `fix_*.py`, `update_*.py`, `inject*.py` 등)가 루트에 남아 있어 저장소 구조가 다소 복잡함(실제 웹 동작에는 무관하나 혼동 소지 있음).
- **`README.md` 디렉터리 표기 불일치**: `README.md` 내 폴더 목록에 `04_cooling_tower/`로 구 명칭이 남아 있음(실제 경로는 `04_psychrometrics/`).
- **외부 CDN 의존성**: Tailwind CSS, FontAwesome, Chart.js, MathJax, `psychrolib`를 CDN으로 로드하므로 완전 오프라인 환경에서는 스타일·차트·계산 기능이 제한됨.
- **실브라우저(모바일/데스크톱) 시각 회귀 테스트 미실시**: 정적 코드 및 수식 검증은 완료했으나, 모바일 실기기 뷰포트에서의 터치/스크롤·차트 렌더링 최종 점검은 별도 확인 필요.

---

## 5. 다음 할 일 (TODO, 우선순위순)

1. **[P1] 실브라우저(데스크톱 & 모바일) 통합 UI/기능 검증**: `01_ihx/`(슬라이더·탭 전환), `03_research_paper/`(35건 필터·모달·외부 DOI/특허 링크), `04_psychrometrics/`(6대 프리셋·A→B 프로세스 벡터·차트 경계값) 동작 확인.
2. **[P2] 루트 레거시 `.py` 스크립트 정리 및 `README.md` 현행화**: 불필요한 일회성 패치 스크립트 아카이빙 또는 삭제, `README.md`의 `04_cooling_tower/` $\rightarrow$ `04_psychrometrics/` 및 최신 5대 모듈 구조 반영.
3. **[P3] `03_research_paper/` 상세 노트(`.md`) 누락분 보완**: 신규 추가된 검증 논문·특허(ID 23-35)의 개별 마크다운 리뷰 노트 파일 작성 및 `file_url` 연결.
4. **[P4] 오프라인 사용성 대비(선택)**: 현장/보안망 열람 필요 시 `psychrolib` 및 핵심 JS 라이브러리의 `assets/` 로컬 번들링 검토.
