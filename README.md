---
title: pr-slack-notifier
theme:
  path: ./presenterm-theme.yaml
---

```bash +exec_replace
figlet -f standard "PR Slack" && figlet -f standard "Notifier"
```

GitHub PR 알림을 Slack으로 전달하는 CLI 도구

- Rust로 작성
- GitHub Enterprise API에서 열린 PR 조회
- 리뷰 미완료 리뷰어에게 Slack 리뷰 요청 알림 발송
- Assignee에게 리뷰어 알림 발송 안내 DM 전송

<!-- end_slide -->

## 왜 만들었나?

사내 GitHub Enterprise는 외부 서비스 직접 연동이 불가

- GitHub for Slack 앱 설치 불가 (네트워크 제한)
- GitHub Actions에서 외부 Slack 호출 불가
- GHE Webhook을 외부로 보낼 수 없는 구조

**해결**: 내부 네트워크에서 GHE API를 polling하고, Slack API로 발송하는 중계 도구를 직접 만들었다

```text
[사내 네트워크]           [실행 환경]            [외부]
  GHE API    ←────→   pr-slack-notifier   ────→   Slack API
```

<!-- end_slide -->

## 기능

- 여러 조직의 모든 열린 PR 조회 (draft 제외)
- 리뷰 미완료 리뷰어에게 Slack 리뷰 요청 알림 발송
- Assignee에게 리뷰어 알림 발송 안내 DM 전송
- Bot Token으로 `conversations.open` → `chat.postMessage` API를 통해 개인 DM 전송
- Block Kit 기반 깔끔한 메시지 포맷
- dry-run 모드로 실제 전송 없이 미리보기
- 알림 전송 전 리뷰어별 PR 내용을 확인하고 전송 여부를 선택 (기본 동작)
- `--auto-send` 옵션으로 확인 없이 자동 전송
- `--verbose` 옵션으로 상세 로그 출력

<!-- end_slide -->

## 사전 요구사항 및 빌드

### 사전 요구사항

- Rust toolchain (1.85+)
- GitHub Personal Access Token (repo 읽기 권한)
- Slack Bot Token

### 빌드

```bash
# 릴리스 빌드 (strip + LTO 최적화 적용)
make build

# 린트 + 포맷 + 빌드 검증 (CI용)
make check

# /usr/local/bin에 설치
sudo make install
```

<!-- end_slide -->

## 설정: config.json

### config.json

```bash
# config-sample.json 을 복사하여 config.json을 생성합니다.
cp config-sample.json config.json
```

| 필드 | 설명 |
|---|---|
| `GITHUB_API_URL` | GitHub Enterprise API base URL |
| `GITHUB_ORGS` | GitHub 조직명 (문자열 또는 배열) |
| `GITHUB_TOKEN` | GitHub Personal Access Token |
| `SLACK_BOT_TOKEN` | Slack Bot Token |
| `REMINDER_HOURS` | 리마인더 기준 시간 (예: `48` → 48시간 이상 경과된 PR만 알림, 미설정 시 전체) |
| `USER_MAPPING` | GitHub username → Slack user ID 매핑 |

```json
{
    "GITHUB_API_URL": "https://your-domain/api/v3",
    "GITHUB_ORGS": ["your-org-1", "your-org-2"],
    "GITHUB_TOKEN": "ghp_xxx...",
    "SLACK_BOT_TOKEN": "xoxb-xxx...",
    "REMINDER_HOURS": 48,
    "USER_MAPPING": {
        "github-username": "U01ABCDEF"
    }
}
```

### 환경변수

환경변수가 설정되어 있으면 `config.json`보다 우선합니다.

```bash
export GITHUB_TOKEN="ghp_xxxxx"
export SLACK_BOT_TOKEN="xoxb-xxxxx"
```

### USER_MAPPING 설정

GitHub username과 Slack user ID를 매핑합니다.

Slack user ID 확인 방법:

- Slack에서 사용자 프로필 클릭 → 더보기(⋯) → **멤버 ID 복사** (`U01ABCDEF` 형식)

```json
{
    "USER_MAPPING": {
        "hong-gildong": "U01ABCDEF",
        "kim-cheolsu": "U02GHIJKL"
    }
}
```

<!-- end_slide -->

## Slack Bot 권한 설정

**OAuth & Permissions** → **Bot Token Scopes**에 다음 권한 추가:

- `chat:write` - 메시지 전송
- `im:write` - DM 전송

<!-- column_layout: [1, 2] -->

<!-- column: 0 -->
![Slack Bot Permission Scopes](images/slack_bot_permission_scopes.png)

<!-- end_slide -->

## Slack Bot 앱 설치

권한 추가 후 **Install App to Workspace**로 앱을 워크스페이스에 설치 (또는 재설치)

- scope 변경 시 반드시 **Reinstall App**해야 토큰에 반영됨 (재설치 안 하면 `missing_scope` 에러 발생)
- 설치 후 발급되는 `xoxb-...` 토큰을 `SLACK_BOT_TOKEN`에 설정
<!-- column_layout: [1, 2] -->

<!-- column: 0 -->

![Slack Bot Install App](images/slack_bot_install_app.png)

<!-- end_slide -->

## 사용법

```bash
# 기본 실행
make run
# 또는
./target/release/pr-slack-notifier

# dry-run 모드 (실제 전송 없이 미리보기)
make dry-run
# 또는
pr-slack-notifier --dry-run

# 확인 없이 자동 전송
pr-slack-notifier --auto-send

# 설정 파일 지정
pr-slack-notifier --config /path/to/config.json

# 옵션 조합
pr-slack-notifier --dry-run --config ./my-config.json

pr-slack-notifier --version
```

### 사용법: 자동 실행 (cron)

평일(월~금) 업무 시간(09:00 ~ 20:00)에 3시간마다 자동 전송하고 로그를 파일에 남기려면:

```bash
# crontab -e
0 9-20/3 * * 1-5 /Users/ysoftman/workspace/pr-slack-notifier/target/debug/pr-slack-notifier --auto-send --config /Users/ysoftman/workspace/pr-slack-notifier/config.json 2>> /Users/ysoftman/workspace/pr-slack-notifier/send_log.log
```

### 사용법: Docker

```bash
# 빌드
make docker

# 실행
docker run --rm \
  -v $(pwd)/config.json:/config.json \
  pr-slack-notifier --config /config.json

# 환경변수로 실행
docker run --rm \
  -e GITHUB_TOKEN="ghp_xxxxx" \
  -v $(pwd)/config.json:/config.json \
  pr-slack-notifier --config /config.json
```

<!-- end_slide -->

## 메시지 예시

알림 메시지는 Block Kit 형식으로 전송됩니다:

**리뷰어 알림 DM:**

```text
📬 PR 리뷰 요청

@hong-gildong님, 리뷰가 필요한 PR이 2건 있습니다.

────────────────
my-api#42: API 응답 캐싱 추가
👀 Reviewer

my-sdk#15: SDK v2 마이그레이션
👀 Reviewer
────────────────
🤖 PR Notifier | 리뷰 요청 알림
```

**Assignee 알림 발송 안내 DM:**

```text
📣 PR 리뷰 알림 발송 안내

@kim-cheolsu님, 아래 PR의 리뷰어들에게 리뷰 요청 알림을 보냈습니다.

my-api#42: API 응답 캐싱 추가
📨 알림 대상: @hong-gildong, @lee-younghee
────────────────
🤖 PR Notifier | 리뷰 알림 발송 안내
```

<!-- end_slide -->

<!-- skip_slide -->

## Release

릴리스 노트는 [git-cliff](https://git-cliff.org)로 커밋 이력에서 생성한다(설정: `cliff.toml`). 버전 태그(`v0.1.1` 처럼 `v` 붙은 semver)를 올리면 release workflow(`.github/workflows/release.yml`)가 그 태그의 변경 내용으로 GitHub 릴리스를 만든다. 릴리스가 이미 있으면 노트만 갱신한다. 예: v0.1.1 릴리스 (macOS, `pbcopy`/`pbpaste` 사용)

```bash
# 다음 버전 확인(conventional commits 기준)
git cliff --bumped-version
# 버전 태그를 만들고 main 과 함께 원격에 올리면 release workflow 가 GitHub 릴리스를 만든다
git tag v0.1.1
git push origin main v0.1.1
# 가장 최근 태그 버전의 변경 내용만, changelog header 없이 클립보드에 복사
git cliff --strip all --latest | pbcopy
# 노트를 고쳐야 하면 클립보드 내용(필요하면 고친 뒤)으로 GitHub 릴리스 노트를 바꾼다
gh release edit v0.1.1 --notes "$(pbpaste)"
```

<!-- end_slide -->

## 프레젠테이션

[presenterm](https://github.com/mfontanini/presenterm)으로 이 문서를 슬라이드로 볼 수 있습니다.

```bash
presenterm -X README.md
```
