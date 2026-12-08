# OrderLab | Python CI/CD 실습

**[CI·CD 성공 및 커버리지](https://github.com/hyeonwang/github-actions-practice/actions/runs/46023663269)** · **[배포된 주문 매출 보고서](https://hyeonwang.github.io/github-actions-practice/)**

## 교안 실습 확인

| 교안 | 구현 및 테스트 | 확인할 결과 |
| --- | --- | --- |
| Level 1 · 19쪽 | 주문 소계의 정상·0·음수 테스트와 Ruff 검사. [가격 테스트](tests/test_pricing.py) | [Ruff F401과 pytest 실패 재현](https://github.com/hyeonwang/github-actions-practice/actions/runs/46020902468) |
| Level 2 · 25쪽 | 할인 후 배송비 경계는 49,999·50,000·50,001원으로 확인하고, 할인율 -1%·101%를 예외로 검사. [가격 테스트](tests/test_pricing.py) | [PR에서 검사 통과](https://github.com/hyeonwang/github-actions-practice/actions/runs/46021300215) |
| Level 3 · 31쪽 | `tmp_path`와 fixture로 정상·빈 파일·누락 파일·숫자 변환 오류 검증. [CSV 테스트](tests/test_csv_report.py) | [Ubuntu·Windows 커버리지 XML](https://github.com/hyeonwang/github-actions-practice/actions/runs/46023663269#artifacts) |
| Level 4 · 39쪽 | 주문 생성·조회와 오류 응답을 `TestClient`로 검증. [API 테스트](tests/test_api.py) · [CI 워크플로](.github/workflows/ci-cd.yml) | [PR에서 lint·Ubuntu 테스트·Windows 테스트 통과](https://github.com/hyeonwang/github-actions-practice/actions/runs/46021300215) |
| Level 5 · 46쪽 | 샘플 CSV에서 HTML 생성. `main` Push에서 lint와 두 환경 테스트가 성공하면 Pages 배포. [보고서 생성 코드](generate_report.py) | [실패 시 배포 건너뜀](https://github.com/hyeonwang/github-actions-practice/actions/runs/46023640096) · [복구 후 배포 성공](https://github.com/hyeonwang/github-actions-practice/actions/runs/46023663269) |

[성공한 실행](https://github.com/hyeonwang/github-actions-practice/actions/runs/46023663269)에서 두 운영체제 각각 **24개 테스트가 통과**했으며, `orderlab`의 라인 커버리지는 **100%**였다. [PR #2](https://github.com/hyeonwang/github-actions-practice/pull/2)에서는 검사가 통과하고 배포는 건너뛴 기록을 확인할 수 있다.

## 실행 방법

Python 3.14에서 프로젝트 루트를 열고 실행한다.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
ruff check .
ruff format --check .
python -m pytest -q --cov=orderlab --cov-report=term-missing --cov-report=xml
python generate_report.py
```

macOS/Linux에서는 `source .venv/bin/activate`로 가상환경을 켠다. 샘플 보고서는 `site/index.html`에 생성되며 매출은 **35,000 KRW**다.

## Actions에서 확인하기

- `Actions → OrderLab CI-CD`의 실행 상세에 lint, Ubuntu 테스트, Windows 테스트가 표시된다. Artifacts에는 OS별 `coverage-xml-*`이 올라간다.
- PR에서 테스트 기댓값을 20,000에서 20,001로 바꾸면 pytest가 `AssertionError`로 실패한다. 실패한 테스트의 실제값과 기댓값을 비교하고, 기댓값을 복구하여 같은 PR에서 CI가 통과하는지 확인한다.
- 사용하지 않는 import를 추가하면 Ruff의 `F401`이 발생한다. import를 제거하고 `ruff check .`를 다시 실행한다.
- Pages 게시 소스는 `Settings → Pages → Source → GitHub Actions`다. 배포 주소는 성공한 실행의 `github-pages` 환경에서 확인한다.

[실패 재현 실행](https://github.com/hyeonwang/github-actions-practice/actions/runs/46020902468)에서는 Ruff `F401`과 pytest `AssertionError`를 확인할 수 있다. 같은 PR의 다음 커밋에서 import와 기댓값을 복구했다.

## GitHub Actions 예제

[교수님 실습 저장소](https://github.com/DBChoi85/git-practice)의 예제를 `.github/workflows`에 정리했다. Actions에서 `workflow_dispatch` 예제를 골라 **Run workflow**로 실행한다.

- **기본 구조와 오류** — `hello.yml`, `manual.yaml`, `shell.yaml`, `yaml_error.yaml`, `run_time_error.yaml`. [워크플로 문법 오류 예제](practice/workflow_error.yaml)는 `job:`을 `jobs:`로 고치는 연습에 사용한다.
- **컨텍스트와 변수** — `context.yaml`, `env.yaml`, `env_ref.yaml`, `inter_env_ref.yaml`, `val_ref.yaml`, `secret_ref.yaml`. 변수·시크릿은 Actions 설정에서 실습용 값으로 지정할 수 있다. 시크릿 예제는 설정 여부를 출력한다.
- **표현식과 함수** — `literal.yaml`, `operator.yaml`, `object-filter.yaml`, `string-function.yaml`, `string-create.yaml`, `json-function.yaml`, `hash.yaml`.
- **실행 조건과 이름** — `condition.yaml`, `condition-workflow.yaml`, `status-check.yaml`, `job-status.yaml`, `run-name.yaml`. 상태 함수 실습에서는 실패와 건너뜀 자체가 관찰 대상이다.
- **실행 중 값 전달** — `var.yaml`, `job-output.yaml`. 같은 job의 다음 step에는 `GITHUB_ENV`, 다른 job에는 `GITHUB_OUTPUT`과 `needs`를 사용한다.
- **이슈 이벤트** — `issue-comment.yaml`은 새 이슈 이벤트에서 실행한다. `push-issue.yaml`은 `practice/push-issue` 브랜치의 Push에서 실행한다.
