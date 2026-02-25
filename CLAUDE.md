# WSMP-Docs 프로젝트

무선 센서 모니터링 플랫폼(WSMP) 사용자 문서 사이트.

## 기술 스택

- **정적 사이트 생성기**: Hugo (extended)
- **테마**: Hextra (Hugo module 방식)
- **배포**: GitHub Pages (GitHub Actions)
- **언어**: 한국어 (ko)

## 프로젝트 구조

```
wsmp-docs/
├── hugo.yaml                 # Hugo 설정 (baseURL, 메뉴, 테마 파라미터)
├── go.mod / go.sum           # Hugo module 의존성 (Hextra)
├── content/
│   ├── _index.md             # 랜딩 페이지 (hextra-home 레이아웃)
│   ├── docs/                 # 사용 가이드
│   │   ├── _index.md         # "사용 가이드"
│   │   ├── getting-started/  # w:1 "시작하기"
│   │   │   ├── system-overview.md   # w:1 시스템 개요
│   │   │   └── access.md           # w:2 접속 및 화면 구성
│   │   ├── overview/         # w:2 "Overview"
│   │   │   ├── kit-status.md        # w:1 Kit 상태 목록
│   │   │   ├── map.md               # w:2 지도
│   │   │   ├── vulnerable-sensors.md # w:3 취약 센서
│   │   │   ├── event-table.md       # w:4 이벤트 테이블
│   │   │   └── auto-refresh.md      # w:5 자동 갱신 및 일상 점검
│   │   ├── assets/           # w:3 "Assets"
│   │   │   ├── train-layout.md      # w:1 열차 배치도
│   │   │   ├── sensor-panel.md      # w:2 센서 목록 패널
│   │   │   ├── timeseries-chart.md  # w:3 시계열 차트
│   │   │   ├── time-range.md        # w:4 시간 범위 선택
│   │   │   └── live-mode.md         # w:5 실시간 모드 및 기타
│   │   ├── analysis/         # w:4 "Analysis"
│   │   │   ├── period-comparison.md # w:1 기간별 비교
│   │   │   ├── sensor-comparison.md # w:2 센서간 비교
│   │   │   ├── trend.md             # w:3 장기 추세
│   │   │   ├── matrix.md            # w:4 센서 매트릭스
│   │   │   └── pdf-export.md        # w:5 PDF 내보내기 및 활용 예시
│   │   ├── diagnostics/      # w:5 "Diagnostics"
│   │   │   ├── overall.md           # w:1 전체 분석
│   │   │   └── segment.md           # w:2 구간 분석
│   │   ├── ai-assistant/     # w:6 "AI 어시스턴트" (단일 _index.md)
│   │   └── reference/        # w:7 "레퍼런스"
│   │       ├── sensor-specs.md      # w:1 센서 사양
│   │       ├── thresholds.md        # w:2 임계값 기준
│   │       ├── alarm-types.md       # w:3 알람 유형
│   │       ├── data-rollup.md       # w:4 데이터 집계
│   │       └── glossary.md          # w:5 용어집
│   ├── scenarios/            # 사용 시나리오
│   │   ├── daily-check.md           # w:1 일상 점검
│   │   ├── anomaly-response.md      # w:2 이상 감지 대응
│   │   ├── new-campaign.md          # w:3 새 캠페인 시작
│   │   ├── campaign-analysis.md     # w:4 캠페인 분석
│   │   └── demo-workflow.md         # w:5 시연 워크플로우
│   └── blog/                 # 업데이트
├── .github/workflows/deploy.yml  # GitHub Pages 자동 배포
└── public/                   # 빌드 출력 (.gitignore 대상)
```

## 주요 설정

- **baseURL**: `https://teddy-yang-105.github.io/wsmp-docs/`
- **상단 메뉴**: 문서, 시나리오, 업데이트, 검색
- **검색**: flexsearch (forward tokenize)
- **테마 모드**: system (다크/라이트 토글 있음)

## 콘텐츠 원본

메인 프로젝트 `../wsmp-platform/docs/user-guide/`에 콘텐츠 원본이 있음.
원본 9개 파일을 Hugo frontmatter 추가 + 소제목 기준 분할하여 content/에 배치 완료.

## 개발 명령어

```bash
hugo server              # 로컬 개발 서버 (localhost:1313)
hugo --gc --minify       # 프로덕션 빌드
```

## 콘텐츠 매핑 (원본 → Hugo)

| 원본 파일 | 대상 | 비고 |
|----------|------|------|
| 01-system-overview.md | getting-started/system-overview.md | 단일 파일 |
| 02-getting-started.md | getting-started/access.md | 단일 파일 |
| 03-overview.md | overview/ 하위 5개 | 소제목별 분할 |
| 04-assets.md | assets/ 하위 5개 | 소제목별 분할 |
| 05-analysis.md | analysis/ 하위 5개 | 소제목별 분할 |
| 06-diagnostics.md | diagnostics/ 하위 2개 | 소제목별 분할 |
| 07-ai-assistant.md | ai-assistant/_index.md | 단일 합침 |
| 08-reference.md | reference/ 하위 5개 | 소제목별 분할 |
| 09-scenarios.md | scenarios/ 하위 5개 | 시나리오별 분할 |

## 작업 이력

- 2026-02-25: 원본 콘텐츠 매핑 완료
  - wsmp-platform/docs/user-guide/ → content/ 매핑 (9개 원본 → 30개 페이지)
  - 긴 파일은 소제목 기준 분할, 짧은 파일은 _index.md에 합침
  - Hugo frontmatter(title, weight) 추가
- 2025-02-25: Hugo + Hextra 초기 뼈대 세팅 완료
  - baseURL을 GitHub Pages URL로 수정
  - 섹션 타이틀을 요구사항에 맞게 조정
  - content/ 구조: docs(7개 섹션), scenarios, blog
