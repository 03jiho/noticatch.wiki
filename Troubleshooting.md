# 문제 해결 (Troubleshooting)

증상으로 찾아 보세요. 환경 준비는 [[시작하기\|Getting-Started]], 작업 규칙은 [[개발 가이드\|Development-Guide]]에 있습니다. ([[홈\|Home]]으로 돌아가기)

해결되지 않으면 [이슈](https://github.com/03jiho/noticatch/issues/new/choose)를 올려 주세요. 실행한 명령, 에러 전체 문구, Python 버전을 같이 적어 주시면 빨리 찾을 수 있습니다.

## 1. git

### push가 거절된다 (`rejected ... fetch first` / `non-fast-forward`)

- **원인:** 자동화 워크플로우가 `main`에 직접 커밋(`chore(sprint): ... [skip ci]`)하기 때문에 로컬이 원격보다 뒤처졌습니다.
- **해결:** 최신 `main`을 받아 내 브랜치를 그 위로 옮깁니다.

```bash
git fetch origin
git rebase origin/main
git push --force-with-lease origin <내-브랜치>
```

`main`에 직접 push하려는 게 아니라면 위 순서로 충분합니다. `--force`는 쓰지 말고 `--force-with-lease`를 쓰세요.

### PR에서 `metrics/`, `reports/`, `README.md` 충돌이 난다

- **원인:** 자동 생성 파일을 로컬에서 스크립트로 다시 만들어 커밋했습니다.
- **해결:** 해당 파일은 `main` 쪽 내용을 그대로 두고 내 변경에서는 뺍니다.

```bash
git checkout origin/main -- metrics reports docs/images
git commit -m "chore: 자동 생성 파일 변경 되돌리기"
```

`README.md`는 직접 쓴 부분만 남기고 `<!-- DORA:START -->`·`<!-- SPRINT:START -->` 사이는 `main`의 것을 씁니다.

## 2. 스크립트

### `ModuleNotFoundError: No module named 'yaml'`

`bootstrap_backlog.py`는 PyYAML이 필요합니다. `pip install pyyaml`

### `ModuleNotFoundError: No module named 'matplotlib'`

`sprint_metrics.py`는 차트를 그리려고 matplotlib이 필요합니다. `pip install matplotlib`

### `externally-managed-environment` 오류로 pip 설치가 안 된다

시스템 Python에 직접 설치하지 말고 가상환경을 씁니다.

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install matplotlib pyyaml
```

### `HTTP 403` / `rate limit exceeded`

- **원인:** 토큰 없이 실행하면 GitHub API 요청이 시간당 60회로 제한됩니다.
- **해결:** 읽기 권한만 있는 토큰을 환경변수로 넘깁니다.

```bash
export GITHUB_TOKEN=<토큰>
python3 scripts/dora_metrics.py
```

토큰을 코드나 커밋에 넣지 마세요.

### 스크립트를 돌렸더니 `git status`에 파일이 잔뜩 바뀌었다

정상입니다. `dora_metrics.py`와 `sprint_metrics.py`는 `README.md`, `metrics/`, `reports/`, `docs/images/`를 덮어씁니다. 연습으로 돌렸다면 커밋하지 말고 되돌립니다.

```bash
git restore .
git clean -fd     # 추적되지 않는 파일을 모두 지우므로, 지우기 싫은 새 파일이 있으면 먼저 옮겨 두세요
```

### 스프린트 표에 마일스톤이 안 나온다 / 번다운이 비어 있다

- 마일스톤 설명에 `기간: YYYY-MM-DD ~ YYYY-MM-DD` 형식의 줄이 있어야 스프린트로 인식됩니다.
- 포인트는 이슈의 `size: N` 라벨로 계산합니다. 라벨이 없는 이슈는 0점으로 계산됩니다.
- 이슈를 닫지 않으면 Velocity는 0입니다. 완료한 이슈는 닫아 주세요.

## 3. GitHub Actions

### Deploy 실패: `Get Pages site failed` 또는 Pages 404

- **원인:** 저장소에서 GitHub Pages가 켜져 있지 않거나, 빌드 방식이 Actions로 되어 있지 않습니다.
- **해결:** 저장소 Settings → Pages → Build and deployment → Source를 **GitHub Actions**로 선택한 뒤, Actions 탭에서 Deploy를 다시 실행(Re-run)합니다. 포크한 저장소에서도 같은 설정이 필요합니다.

### 대시보드가 비어 있다 / "데이터 없음"만 보인다

- 대시보드는 `main` 브랜치의 `metrics/dora-latest.json`을 읽습니다. 로컬 파일을 고쳐도 화면은 바뀌지 않습니다.
- 지표는 **최근 30일** 안의 배포만 셉니다. 한 달 넘게 `main`에 코드를 push하지 않으면 Deployment Frequency가 0이 되고 나머지는 "데이터 없음"이 됩니다.
- `metrics/`, `reports/`만 바뀐 push는 Deploy를 실행하지 않습니다(`deploy-pages.yml`의 `paths-ignore`). 자동 갱신 커밋은 배포로 세지 않습니다.
- 배포 기록을 만들려면 Actions 탭 → Deploy → Run workflow로 수동 실행하거나 문서·코드 변경을 `main`에 머지합니다.
- 화면 구성만 보고 싶다면 주소 뒤에 `?demo=1`을 붙이세요.

### DORA 지표 숫자가 어제와 달라졌다

집계 창(30일)이 하루씩 밀리면서 오래된 배포가 빠지기 때문입니다. 버그가 아닙니다. 창 길이는 `WINDOW_DAYS`로 바꿀 수 있습니다.

### 워크플로우가 자동으로 안 돈다

- 스케줄(`cron`) 워크플로우는 기본 브랜치에 있는 파일만 실행되고, 저장소에 60일 동안 활동이 없으면 GitHub가 자동으로 멈춥니다. Actions 탭에서 다시 켜세요.
- 포크한 저장소는 보안상 워크플로우가 꺼진 채로 시작합니다. Actions 탭에서 "I understand my workflows, go ahead and enable them"을 눌러야 합니다.

### Bootstrap Backlog를 실행했는데 이슈가 늘지 않는다

같은 제목의 이슈나 마일스톤이 이미 있으면 건너뜁니다(`skip (exists)`). 중복 생성을 막기 위한 동작입니다. 새로 만들려면 `project/backlog.yml`에 **다른 제목**으로 항목을 추가하세요.

### PR 제목 검사 실패 (`PR 제목이 Conventional Commits 형식이 아닙니다`)

이 검사는 PR [#21](https://github.com/03jiho/noticatch/pull/21)이 머지되면 적용됩니다. 실패하면 PR 제목을 `type(scope): 설명` 형식으로 고치세요. 제목을 수정하면 검사가 자동으로 다시 돕니다. 허용 type은 [[개발 가이드\|Development-Guide]]의 표를 보세요.

## 4. Wiki

### Wiki를 수정할 수 없다 / Edit 버튼이 안 보인다

저장소 Settings → General → Features에서 Wikis가 켜져 있는지 확인하세요. 편집 권한은 저장소 협업자에게만 있는 것이 기본값입니다.
