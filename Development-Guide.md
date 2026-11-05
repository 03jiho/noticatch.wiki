# 개발 가이드 (Development Guide)

변경을 만들어 `main`에 넣기까지의 규칙입니다. 환경 준비는 [[시작하기\|Getting-Started]], 에러는 [[문제 해결\|Troubleshooting]]을 보세요. ([[홈\|Home]]으로 돌아가기)

## 1. 흐름 한눈에 보기 (GitHub Flow)

```
이슈 확인 → 최신 main에서 브랜치 → 작업 + 커밋 → push → PR → 리뷰 → Squash and merge → 브랜치 삭제
```

- `main`에는 직접 push하지 않습니다. 모든 변경은 PR을 거칩니다.
- `main`에 머지되면 Deploy가 돌아 대시보드가 배포됩니다. `main`은 항상 배포 가능한 상태여야 합니다.

## 2. 브랜치

작업 시작 전에 항상 최신 `main`에서 따세요. 자동화 봇이 `main`에 직접 커밋하므로 로컬 `main`은 금방 뒤처집니다.

```bash
git checkout main
git pull --ff-only origin main
git checkout -b feat/keyword-subscription
```

| 접두사 | 용도 | 예시 |
|---|---|---|
| `feat/` | 새 기능 | `feat/school-notice-crawler` |
| `fix/` | 버그 수정 | `fix/duplicate-notice` |
| `docs/` | 문서 | `docs/review-guide` |
| `chore/` | 설정·잡무 | `chore/codeowners-pr-template` |
| `ci/` | GitHub Actions | `ci/pr-title-lint` |
| `refactor/`, `test/` | 구조 개선, 테스트 | `test/dedupe-cases` |

규칙: 소문자와 하이픈만 쓰고, 이슈 하나 또는 목적 하나당 브랜치 하나를 씁니다.

## 3. 커밋 메시지 (Conventional Commits)

```
type(scope): 설명

본문(선택): 무엇을, 왜 바꿨는지

Closes #12   ← 이슈 연결(선택)
```

| type | 쓰임 |
|---|---|
| `feat` | 사용자에게 보이는 새 기능 |
| `fix` | 버그 수정 |
| `docs` | 문서만 변경 |
| `style` | 동작이 같은 포맷 변경 |
| `refactor` | 동작이 같은 구조 개선 |
| `test` | 테스트 추가·수정 |
| `build` | 빌드·의존성 |
| `ci` | GitHub Actions 등 CI 설정 |
| `chore` | 위에 해당하지 않는 잡무 |
| `perf` | 성능 개선 |
| `revert` | 되돌리기 |

- 제목은 **72자 이내**, 마침표 없이, 명령형 또는 명사형으로 씁니다.
- scope는 소문자입니다(예: `crawler`, `api`, `github`, `review`).
- 호환성을 깨는 변경은 type 뒤에 `!`를 붙입니다(`feat(api)!: ...`).

좋은 예 / 나쁜 예:

```
feat(crawler): 학과 게시판 크롤러 추가        (좋음)
ci(github): PR 제목 형식 검사 워크플로우 추가  (좋음)
fix: null 처리 오류 수정                       (좋음)

수정함                                          (나쁨: type 없음, 내용 불명)
feature: 크롤러                                 (나쁨: type은 feat)
```

## 4. Pull Request

1. 브랜치를 push하고 GitHub에서 PR을 엽니다. PR 템플릿이 자동으로 채워집니다.
2. **PR 제목도 같은 형식**으로 씁니다. Squash and merge를 하면 PR 제목이 그대로 `main`의 커밋 메시지가 됩니다.
3. 템플릿의 `관련 이슈`에 `closes #번호`를 적으면 머지될 때 이슈가 자동으로 닫힙니다. 이슈를 닫지 않고 참고만 할 때는 `관련: #번호`로 씁니다.
4. 변경 내용과 확인 방법을 구체적으로 적습니다. 리뷰어가 따라 해 볼 수 있어야 합니다.
5. PR은 **하나의 목적**만 가집니다. 크면(대략 300줄 이상) 나눕니다. 자동 생성 파일은 제외합니다.

## 5. 리뷰

### 코멘트 태그

| 태그 | 의미 | 머지 조건 |
|---|---|---|
| `[MUST]` | 버그, 보안, 요구사항·저장소 규칙 위반 | 반영되거나 합의된 뒤에만 머지 |
| `[SHOULD]` | 가독성, 네이밍, 중복, 테스트 보강 | 반영하지 않으면 이유를 답글로 |
| `[Q]` | 의도를 묻는 질문 | 답변 후 필요하면 [MUST]/[SHOULD]로 전환 |
| `[NIT]` | 오타, 공백 같은 사소한 것 | 선택 |
| `[GOOD]` | 칭찬 | - |

작성 형식: **무엇이 문제인지 한 문장 → 왜(근거) → 제안**

```
[MUST] 브랜치 접두사가 README와 다릅니다(feature/ vs feat/).
외부 기여자가 이 문서를 따르면 규칙이 어긋납니다.
제안: feat/ 로 통일해 주세요.
```

### 결과 제출

| 상황 | GitHub 선택 |
|---|---|
| `[MUST]`가 하나라도 있음 | Request changes |
| `[MUST]` 없음 | Approve (`[SHOULD]`는 남겨도 됨) |
| 질문만 있음 | Comment |

더 자세한 체크리스트는 리뷰 가이드 PR([#19](https://github.com/03jiho/noticatch/pull/19))의 `docs/REVIEW_GUIDE.md`에 있습니다. 머지되면 저장소의 `docs/` 폴더에서 볼 수 있습니다.

## 6. 머지

- 조건: `[MUST]` 모두 해결, CI 통과, 리뷰어 승인(리뷰어가 없는 1인 개발 기간에는 작성자가 `[MUST]` 해결과 CI 통과를 확인하고 머지).
- 방식: **Squash and merge**. 머지한 뒤 작업 브랜치를 삭제합니다.

## 7. 이슈와 스프린트

- 스프린트 = 마일스톤 하나, 기간 2주.
- 작업을 시작하면 이슈에 본인을 Assignee로 지정합니다. 이 시각이 Cycle Time의 시작점입니다.
- 라벨은 `type:`, `area:`, `priority:`(P0~P2), `size:`(1·2·3·5·8, 스토리 포인트)를 붙입니다. 8은 너무 크니 쪼갭니다.
- 스프린트 지표(Velocity, Burndown)는 이 규칙대로 라벨이 붙어 있어야 맞게 계산됩니다.

## 8. 자동 생성 파일 다루기

`metrics/`, `reports/`, `docs/images/burndown.png`, `docs/images/velocity.png`, `README.md`의 `<!-- DORA:START -->`·`<!-- SPRINT:START -->` 구간은 워크플로우가 덮어씁니다.

- 직접 고치지 마세요. 고쳐도 다음 실행 때 사라지고, 충돌의 원인이 됩니다.
- 표시 방식을 바꾸고 싶으면 `scripts/`의 스크립트를 고칩니다.
- 새 워크플로우를 추가할 때는 `permissions`를 필요한 최소 범위로 지정하고, 사용자 입력(PR 제목, 이슈 본문 등)을 셸 명령에 직접 끼워 넣지 말고 `env`로 전달합니다.
