# 🚀 DeepReading: 지구에서 달까지 — InblanQ 트레이닝 스테이션 (Mars Mission Control)

> 딥독(DeepReading) 융합 논술과 우주 탐사 미션을 결합한 **인터랙티브 문해력·논술 학습 게임** (PWA 지원)

🌐 **라이브 서비스**: https://julesverne.vercel.app/ (메인) · https://dapper-valkyrie-78891c.netlify.app/ (Netlify)  
🏢 **기획·운영**: 인블랭큐 (InblanQ) — 딥독 융합 논술

---

## ✨ 주요 기능

### 1) 대원 등록 및 프로필 관리 (`landing`)
- 이름·나이·나의 꿈·나의 다짐을 입력해 우주 탐사 대원으로 등록하고, 사이드바에서 언제든 프로필을 확인할 수 있습니다.

### 2) 통신 브리핑 (`COMMS`)
- 미션 안내와 스토리 커뮤니케이션 브리핑을 확인할 수 있습니다.

### 3) 융합 독서 학습 미션 (`STUDY`)
- 소설·역사 등 7개 필수 학습 페이지(`LEARNING_PROGRAM`)를 읽고 서술형 질문에 직접 답변하며 논술 사고력을 기릅니다.
- 7개 미션을 모두 완수하면 미션 성공 모달과 함께 최종 완수 리포트를 확인할 수 있습니다.

### 4) 우주 탐사 아케이드 게임 (`GAME`)
- HTML5 Canvas 기반 우주선 조종(`CosmicGame`), 장애물 회피 슈팅, Howler.js 사운드 효과, 플레이 성적에 따른 다양한 배지 해금을 지원합니다.

### 5) 우주 지식 아카이브 (`DATA`)
- 우주 과학 팩트 카드(`SPACE_FACTS`)를 넘겨 보며 배경지식을 넓히고 열독 기록을 쌓을 수 있습니다.

### 6) 명예의 전당 (`HALL`)
- 미션 완료(200점), 서술형 질문 응답(150점), 해금 배지 등급 보너스(희귀/언커먼), 게임 점수, 아카이브 열독, 브리핑 방문을 합산한 실시간 **명예 점수**와 전체 랭킹을 제공합니다.

---

## 📁 프로젝트 구조

```text
mars-mission-control/
├── index.html                        # PWA 메타, OG 태그, Service Worker 등록
├── netlify.toml                      # Netlify 독립 빌드(dist) 및 SPA 리다이렉트 설정
├── vercel.json                       # Vercel SPA 리라이트 설정
└── src/
    ├── App.tsx                       # 6개 탭(landing/comms/status/game/archive/hall) 및 명예 점수 계산
    ├── pages/
    │   └── CosmicGame.tsx            # 우주 탐사 아케이드 게임 메인 화면
    ├── components/
    │   ├── game/                     # 우주선, 탄환, 장애물, 은하/오로라 캔버스, HUD, 배지 UI
    │   ├── modals/                   # 학습 모달(StudyModal), 미션 성공 모달(MissionSuccessModal)
    │   └── views/                    # CommsView, StatusView, ArchiveView, HallOfFameView
    └── data/
        ├── learningProgram.ts        # 7단계 융합 독서·논술 학습 콘텐츠 및 질문
        └── spaceFacts.ts             # 우주 지식 아카이브 카드 데이터
```

---

## 🛠️ 기술 스택

| 구분 | 사용 기술 |
| :--- | :--- |
| **코어 / 언어** | React 19, TypeScript |
| **빌드 도구** | Vite 7 |
| **스타일 / 애니메이션** | Tailwind CSS v4, Framer Motion, Lucide React |
| **사운드 / PWA** | Howler.js, Service Worker (`sw.js`), Web Manifest |
| **배포 / 호스팅** | Vercel, Netlify (`master` 브랜치 자동 배포) |

---

## 🚀 로컬 실행 및 배포 방법

```bash
# 저장소 복제 및 패키지 설치
git clone https://github.com/manodist/mars-mission-control.git
cd mars-mission-control
npm install

# 로컬 개발 서버 실행
npm run dev

# 타입 검사 및 프로덕션 빌드 (dist/ 생성)
npm run build

# 코드 품질(ESLint) 검사 및 빌드 미리보기
npm run lint
npm run preview
```

- `master` 브랜치에 푸시하면 [netlify.toml](./netlify.toml) 및 [vercel.json](./vercel.json) 설정을 통해 자동 배포됩니다.

---

© **인블랭큐 (InblanQ)**. All rights reserved.
