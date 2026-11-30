# GOLDEN TIME OF DAY — Maze featuring Frankie Beverly

> **멀티미디어 콘텐츠 제작 텀 프로젝트** · 프랭키 베벌리와 메이즈(*Maze featuring Frankie Beverly*)의 음악과 유산을 경험하는 인터랙티브 디지털 전시 웹사이트

- **라이브 시연 (Vercel):** https://frankie-beverly.vercel.app/
- **제작자:** 20231044 박해신
- **상세 기획서 (PRD):** [`docs/PRD.md`](./docs/PRD.md)

---

## 1. 프로젝트 개요 및 기획 의도

**Maze featuring Frankie Beverly**는 1970년대부터 따뜻하고 유연한 소울·펑크 그루브로 세대를 넘어 사랑받아 온 미국의 전설적인 R&B 밴드입니다.

본 프로젝트는 기존의 텍스트 나열형 아티스트 소개 페이지에서 벗어나, 관람객이 웹 공간에서 **직접 바이닐(LP)을 꺼내 듣고 시대를 탐색하며 음악과 문화를 체험하는 인터랙티브 디지털 전시**를 목표로 제작했습니다.

- **스토리텔링 기반 아카이브:** 1960년대 결성부터 2024년 고별 투어 및 프랭키 베벌리 별세(1946–2024) 이후까지 이어지는 유산을 시대순으로 구성했습니다.
- **시청각 멀티미디어 경험:** 3D 바이닐 셀렉터, 30초 음원 미리듣기, 전역 미니 플레이어, 라이브 실황 임베드를 한 흐름으로 연결했습니다.
- **개인적 큐레이션 결합:** 객관적인 음반 아카이브와 함께 제작자가 가장 애정하는 추천곡과 감상 노트를 함께 담았습니다.

---

## 2. 웹사이트 구성 (총 6개 섹션)

전체 페이지는 다크 미니멀리즘 톤(`#110E0C`)과 선셋 그라데이션(`#FFF3D1` → `#F4B942` → `#E07A2F` → `#C4492D`) 포인트를 중심으로, 6개의 스택 카드 섹션이 스크롤에 따라 자연스럽게 겹쳐 올라오는 구조입니다.

| 순서 | 섹션 | 주요 구성 및 기능 |
| :-: | :--- | :--- |
| **01** | **`INTRO`** | `Monoton` 선셋 그라데이션 메인 로고 (`MAZE ft / FRANKIE BEVERLY`) 및 마우스 3D 패럴랙스 |
| **02** | **`ABOUT MAZE`** | 4단계 시대별(`1960s–1976` ~ `2000s–2024+`) 2×2 벤토 타임라인 카드 + 다크 페이드 아카이브 사진 통합 |
| **03** | **`DISCOGRAPHY`** | 1977~1993 대표 9개 앨범 3D 바이닐 셀렉터, 클릭 시 중앙 앨범 커버가 회전하는 3D LP 상승 및 30초 미리듣기 (모바일 스와이프 지원) |
| **04** | **`RECOMMENDS`** | 제작자 개인 감상 노트 + 추천 트랙 4곡(`Can't Get Over You`, `We Are One`, `Before I Let Go`, `Golden Time of Day`) 2×2 카드 |
| **05** | **`LIVE`** | YouTube 라이브 실황 임베드(`Live in London '95`, `Before I Let Go LA '86`) 탭 전환 및 시그니처 사운드 3요소 정리 |
| **06** | **`OUTRO`** | `In Loving Memory of Frankie Beverly (1946 — 2024)` 헌정 포트레이트 및 비상업적 교육 과제·출처 고지 푸터 |

---

## 3. 주요 멀티미디어 및 UX 구현 특징

- **GSAP 스택 카드 커튼 스크롤 (`SectionCard`):** `GSAP ScrollTrigger`와 `ResizeObserver` 기반 동적 `sticky` 오프셋을 적용해, 긴 섹션도 잘리지 않고 선셋 그라데이션 커튼으로 부드럽게 전환됩니다.
- **좌측 고정 곡선 롤링 내비게이션 (`LeftRadialMenu`):** 데스크톱 좌측 최상위(`z-[90]`)에 고정된 `Bebas Neue` 곡선 다이얼로 현재 위치를 직관적으로 표시하며, 모바일에서는 컴팩트 드로어 메뉴로 전환됩니다.
- **전역 하단 플로팅 미니 플레이어 (`MiniPlayer` + `AudioPlayerContext`):** 다른 섹션으로 스크롤해도 재생이 끊기지 않는 단일 `<audio>` 인스턴스를 유지하며, 30초 진행 바·음량 슬라이더·음소거를 지원합니다.
- **온디맨드 오디오 및 서버 캐싱:** 페이지 최초 로드 시 음원을 한꺼번에 받지 않고 클릭 시에만 스트리밍하며, `/api/itunes` Route Handler에서 Next.js `"use cache"`로 앨범 메타데이터와 미리듣기 URL을 캐싱합니다.
- **반응형 및 모바일 제스처:** 데스크톱 대형 화면을 기준으로 설계하되, 모바일에서도 3D 바이닐 셀렉터를 터치 스와이프로 탐색할 수 있습니다.

---

## 4. 기술 스택

| 구분 | 사용 기술 |
| :--- | :--- |
| **코어 프레임워크** | Next.js `16.4.6` (App Router), React `19.3.0`, TypeScript `5` |
| **스타일링 & UI** | Tailwind CSS `4.3.3`, shadcn/ui (Radix UI 기반), Lucide React |
| **모션 & 인터랙션** | GSAP (`ScrollTrigger`, `@gsap/react`), Motion (`motion.dev`), Rive / Spline / DotLottie 런타임 |
| **타이포그래피** | Google Fonts (`Monoton`, `Bebas Neue`, `JetBrains Mono`), 로컬 `나눔스퀘어(NanumSquare)` OTF 4종 |
| **외부 API & 임베드** | Apple iTunes Search API (서버 프록시 `/api/itunes`), YouTube Privacy-Enhanced Embed, Spotify 링크 |
| **배포** | Vercel |

---

## 5. 디렉터리 구조

```text
FrankieBeverly/
├── docs/
│   └── PRD.md                           # 프로젝트 기획서 및 상세 설계 문서
├── public/
│   ├── animations/menu-motion.json      # 좌측 메뉴 모션 참고 에셋
│   └── images/                          # 화질 보정 아카이브 사진 (maze-origins.jpg, frankie-outro.jpg)
└── src/
    ├── app/
    │   ├── api/itunes/route.ts          # Apple iTunes Search API 서버 프록시 및 캐싱
    │   ├── fonts/                       # 로컬 나눔스퀘어(NanumSquare) OTF 폰트
    │   ├── globals.css                  # 다크·선셋 테마 토큰 및 3D/페더링 스타일
    │   ├── layout.tsx                   # 폰트 설정, 전역 오디오 Provider, 좌측 메뉴·미니 플레이어
    │   └── page.tsx                     # 6개 섹션 조립
    ├── components/
    │   ├── layout/                      # LeftRadialMenu, MiniPlayer
    │   ├── motion/                      # SectionCard (GSAP), Rive/Spline/Lottie 래퍼
    │   ├── sections/                    # Intro, Timeline, Discography, Curation, SoundLive, Ending
    │   ├── ui/                          # shadcn/ui 공용 컴포넌트
    │   └── vinyl-book/                  # VinylSelector3D (3D 바이닐 셀렉터 & 회전 LP)
    ├── context/AudioPlayerContext.tsx   # 전역 단일 <audio> 재생·볼륨 상태 관리
    └── data/                            # albums.ts, timeline.ts, curation.ts, media.ts
```

---

## 6. 로컬 실행 방법

Node.js(v20 이상 권장) 환경에서 아래 명령으로 로컬 실행 및 빌드 검증을 할 수 있습니다.

```bash
# 1. 의존성 설치
npm install

# 2. 개발 서버 실행 (http://localhost:3000)
npm run dev

# 3. 프로덕션 빌드 및 린트 검증
npm run build
npm run lint
```

---

## 7. 멀티미디어 출처 및 저작권 고지

본 저장소는 공개 배포를 전제로 상업 음원 파일(`.mp3`, `.m4a`, `.wav` 등)을 일절 커밋하지 않는 하이브리드 방식으로 구현되었습니다.

- **음원 30초 미리듣기 및 앨범 커버:** Apple iTunes Search API 공식 공개 데이터 활용 (`/api/itunes`)
- **라이브 공연 영상 및 전체 곡 감상:** YouTube 공식 프라이버시 임베드(`youtube-nocookie.com`) 및 Spotify 외부 링크 제공
- **공연 사진:** [Wikimedia Commons — Frankie Beverly](https://commons.wikimedia.org/wiki/File:Frankie_Beverly.jpg) (촬영: William Henderson / `darkfiber22`, 라이선스: `CC BY 2.0`)

> 본 웹사이트는 멀티미디어 콘텐츠 제작 수업을 위한 **비상업적 교육용 디지털 전시 과제**로 제작되었습니다. 수록된 모든 음악과 앨범 아트워크의 저작권은 원저작권자(Frankie Beverly, Maze, Capitol Records, Warner Records 등 각 권리사)에게 귀속됩니다. 소스 코드는 [MIT License](./LICENSE)를 따릅니다.
