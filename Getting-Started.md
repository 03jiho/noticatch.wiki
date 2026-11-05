# 시작하기 (Getting Started)

저장소를 받아서 현재 있는 것들을 직접 돌려 보기까지의 순서입니다. 처음이면 위에서부터 차례로 따라 하세요.
다음 단계: 코드를 바꿔 PR을 올리려면 [[개발 가이드\|Development-Guide]], 에러가 나면 [[문제 해결\|Troubleshooting]]을 보세요. ([[홈\|Home]]으로 돌아가기)

## 1. 준비물

| 도구 | 버전 | 용도 |
|---|---|---|
| Git | 최근 버전 | 저장소 복제, 브랜치 작업 |
| Python | 3.12 이상 (CI는 3.12, 3.13에서도 확인) | 지표·백로그 스크립트 |
| GitHub 계정 | - | 포크, PR |

선택: `pip install matplotlib` (스프린트 차트), `pip install pyyaml` (백로그 스크립트). 스크립트별로 필요한 패키지는 아래 표에 있습니다.

## 2. 저장소 받기

```bash
git clone https://github.com/03jiho/noticatch.git
cd noticatch
```

외부 기여자는 먼저 GitHub에서 **Fork**한 뒤 본인 계정의 주소로 clone하고, 원본을 `upstream`으로 등록합니다.

```bash
git clone https://github.com/<내-계정>/noticatch.git
cd noticatch
git remote add upstream https://github.com/03jiho/noticatch.git
```

## 3. 폴더 구조

| 경로 | 내용 |
|---|---|
| `scripts/` | `dora_metrics.py`, `sprint_metrics.py`, `bootstrap_backlog.py` |
| `.github/workflows/` | 배포, DORA 지표, 스프린트 지표, 백로그 생성 워크플로우 |
| `.github/` | PR 템플릿, 이슈 템플릿(Bug / Feature) |
| `dashboard/` | DORA 대시보드(정적 페이지, GitHub Pages로 배포) |
| `project/` | `labels.yml`(라벨 체계), `backlog.yml`(초기 백로그) |
| `metrics/`, `reports/` | **자동 생성** 결과(JSON, 주간 보고서). 직접 고치지 않습니다 |
| `docs/images/` | README에 쓰는 차트 이미지(자동 생성 포함) |

## 4. 대시보드 보기

운영 중인 대시보드: https://03jiho.github.io/noticatch/ (가상 데이터 시안: `?demo=1` 붙이기)

로컬에서 띄울 수도 있습니다.

```bash
python3 -m http.server 8000 -d dashboard
# 브라우저에서 http://localhost:8000 (샘플 시안은 http://localhost:8000/?demo=1)
```

> 대시보드는 로컬 파일이 아니라 GitHub의 `main` 브랜치에 있는 `metrics/dora-latest.json`을 읽습니다. 로컬에서 지표를 다시 계산해도 화면은 바뀌지 않습니다.

## 5. 스크립트 실행해 보기

세 스크립트 모두 외부 서버 없이 GitHub REST API만 사용하며, 로컬에서 토큰 없이도 실행됩니다(토큰이 없으면 시간당 요청 횟수 제한이 걸립니다. [[문제 해결\|Troubleshooting]] 참고).

| 스크립트 | 하는 일 | 필요 패키지 | 실행 |
|---|---|---|---|
| `dora_metrics.py` | 배포 기록으로 DORA 4대 지표 계산 | 없음 (표준 라이브러리) | `python3 scripts/dora_metrics.py` |
| `sprint_metrics.py` | 마일스톤별 Velocity·Burndown·Cycle Time | `matplotlib` | `python3 scripts/sprint_metrics.py` |
| `bootstrap_backlog.py` | `project/*.yml`로 라벨·마일스톤·이슈 생성 | `pyyaml` | `DRY_RUN=1 python3 scripts/bootstrap_backlog.py` |

주요 환경변수:

| 변수 | 기본값 | 의미 |
|---|---|---|
| `GITHUB_REPOSITORY` | `03jiho/noticatch` | 분석할 저장소(`owner/repo`). 포크해서 쓸 때 바꿉니다 |
| `GITHUB_TOKEN` | 없음 | 있으면 요청 한도가 늘고, `bootstrap_backlog.py`로 실제 생성도 가능 |
| `WINDOW_DAYS` | `30` | DORA 집계 기간(일) |
| `DRY_RUN` | 없음 | `1`이면 백로그를 실제로 만들지 않고 계획만 출력 |

> **주의:** `dora_metrics.py`와 `sprint_metrics.py`는 실행하면 `README.md`의 자동 갱신 구간, `metrics/`, `reports/`, `docs/images/` 파일을 **덮어씁니다.** 연습으로 돌렸다면 커밋하지 말고 `git restore .` 와 `git clean -fd` 로 되돌리세요(`git clean -fd`는 추적되지 않는 새 파일을 모두 지웁니다). 이 파일들은 GitHub Actions가 알아서 갱신합니다.

처음에는 안전한 `DRY_RUN=1 python3 scripts/bootstrap_backlog.py`로 시작하는 것을 추천합니다. 이미 있는 이슈는 `skip (exists)`로 표시하고 마지막에 `done: 17 issues in backlog file`처럼 요약합니다.

## 6. 자동화가 도는 시점

| 워크플로우 | 언제 | 결과 |
|---|---|---|
| Deploy | `main`에 push (단, `metrics/`, `reports/`만 바뀐 push는 제외) | 대시보드를 GitHub Pages에 배포 |
| DORA Metrics | 매주 월요일 09:00(KST), Deploy 완료 후, 이슈 종료 시 | 지표 JSON·주간 보고서·README 표 갱신 |
| Sprint Metrics | 이슈 종료·라벨·마일스톤 변경 시, 매일 00:00(KST) | 스프린트 보고서·차트 갱신 |
| Bootstrap Backlog | 수동 실행(Actions 탭 → Run workflow) | 라벨·마일스톤·이슈 생성 |

자동 갱신 커밋은 메시지에 `[skip ci]`가 붙어 있고 `main`에 직접 들어옵니다. 그래서 작업 전에는 항상 최신 `main`을 받아야 합니다([[개발 가이드\|Development-Guide]] 참고).

## 7. 다음 단계

1. [[개발 가이드\|Development-Guide]]에서 브랜치·커밋·PR 규칙을 읽습니다.
2. [열린 이슈](https://github.com/03jiho/noticatch/issues)에서 `good first issue` 라벨이나 `size: 1`~`2` 이슈를 고릅니다.
3. 막히면 [[문제 해결\|Troubleshooting]]을 먼저 확인하고, 없으면 이슈를 올려 주세요.
