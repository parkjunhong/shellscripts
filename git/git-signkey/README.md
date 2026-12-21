# 🔑 git-signkey (GitHub / GitLab SSH Signing Key 생성·확인·복사 TUI 도구)

GitHub, GitLab.com, 자가구축 GitLab(Self-Hosted)에서 커밋 및 태그 서명에 사용할 **SSH Signing Key**를 생성하고, 다른 키와 혼동되지 않는 **키 이름 & 웹 `Title` 자동 제안**, **키 내용 확인/복사(비밀키 기본 마스킹 및 `OSC 52` 지원)**, **웹 등록 방법 안내**, **Git Global/Local 설정 및 충돌 요소 진단**을 제공하는 Python 3 표준 라이브러리 전용 TUI/CLI 도구입니다.

---

## ✨ 주요 기능

1. **키 이름 기반 웹 `Title` 스마트 자동 제안**
   - 예: `antigravity-github-signing-key` → `"Antigravity GitHub Signing Key"`
   - `github`, `gitlab`, `ssh`, `ai`, `cli`, `claude`, `antigravity` 등 고유명사 대소문자를 자동 교정하며, 사용자가 직접 수정할 수도 있습니다.
2. **좌우 분할(Split-Pane) Python 3 Pure TUI (`Stdlib-only`)**
   - **상단 바**: 좌측 `<도구명> v<버전> | <모드> | <플랫폼>`, 우측 빨간 `Issues` 배지 + 실시간 시계
   - **좌측 패널**: 플랫폼·호스트·키 이름·웹 Title·이메일·저장 경로·알고리즘·암호문구·Dry-Run 입력 폼 및 `[▶ 키 생성]` / `[↺ 초기화]` 버튼
   - **우측 패널**: `[1]요약` / `[2]공개키` / `[3]비밀키` / `[4]웹등록` / `[5]Git·충돌` 5개 탭 및 원클릭 클립보드 복사 버튼
   - **하단 상태 바**: 좌측 단축키 힌트, 우측 노란 제작자 배지 (`parkjunhong77@gmail.com`)
3. **보안 마스킹 및 AI Agent(Claude 등) 복사 지원**
   - 비밀키는 기본적으로 마스킹(`• • • •`) 처리되며, `[v]` 키 또는 `[보기]` 버튼으로만 평문을 노출합니다.
   - 클립보드 복사는 `wl-copy` → `xclip` → `xsel` → `pbcopy` 순으로 우선 시도하며, 외부 도구가 없는 로컬 GUI(`DISPLAY`) 환경에서는 **Python 내장 `tkinter` 백그라운드 홀더**(비밀키는 `stdin` 파이프로만 전달, 최대 10분 유지 및 다른 앱 복사 시 자동 종료)로 복사합니다. SSH/헤드리스 환경에서는 **`OSC 52`**로 폴백합니다.
   - **Wayland 환경 안내**: Ubuntu/GNOME Wayland에서는 보안 정책상 XWayland(`tkinter`) 클립보드가 GNOME Terminal / Terminator 같은 네이티브 Wayland 앱으로 자동 동기화되지 않으므로, `wl-clipboard`(`wl-copy`) 설치가 필요합니다. `sciectl install --tool git/git-signkey` 실행 시 동반 `git-signkey.post-install` 훅이 Linux Wayland 세션에서만 자동으로 설치를 지원합니다.
   - **비영어 키보드 단축키 지원**: 한글 2벌식 자모(`ㅂ`→`q`, `ㅊ`→`c`, `ㅎ`→`g`, `ㅍ`→`v`, `ㄱ`→`r` 등), 조합용 자모(NFD), 전각 영숫자/공백, 러시아어(ЙЦУКЕН), 그리스어 자판에서도 한/영 전환 없이 단축키가 동작합니다.
   - Claude 작업공간 등 원격/컨테이너 AI Agent에 비밀키를 붙여넣을 때 필요한 `chmod 700 ~/.ssh` / `chmod 600` 명령 스니펫을 제공합니다.
4. **안전한 `--dry-run` 및 덮어쓰기 보호**
   - `--dry-run` 모드에서는 실제 파일을 생성하지 않고 실행 예정 `ssh-keygen` 명령과 웹 등록/Git 설정 안내만 출력합니다.
   - 동일 경로에 키가 이미 존재하면 덮어쓰기를 차단하고 확인 팝업(또는 `--force`)을 요구합니다.
5. **현재 환경 Git 설정 충돌 자동 진단**
   - 로컬 PC의 `git config --global` 및 `--local` 설정을 읽어 `gpg.format`, `user.signingkey`, `user.email`, `commit.gpgsign` 충돌 여부를 자동 분석합니다.

---

## 📦 설치 방법

`sciectl` 도구를 통해 설치하면 본체, Bash 자동완성(`.completion`), `man` 페이지가 시스템 표준 경로에 함께 등록되며, Linux Wayland 세션에서 `wl-copy`가 미설치된 경우 후처리 훅(`git-signkey.post-install`)이 `wl-clipboard` 설치를 지원합니다.

```bash
# 개인 환경 설치 (~/.local/bin)
sciectl install --tool git/git-signkey --target local

# 시스템 전역 설치 (/usr/local/bin)
sciectl install --tool git/git-signkey --target global
```

---

## 🚀 사용법

### 1. 대화형 TUI 실행
```bash
git-signkey
```

### 2. CLI 옵션 (Long Option 전용)

| 옵션 | 설명 | 기본값 |
| :--- | :--- | :--- |
| `--dry-run` | 실제 키 파일을 생성하지 않고 실행 예정 명령과 안내만 시뮬레이션 | 비활성화 |
| `--platform <값>` | 대상 플랫폼 (`github`, `gitlab`, `gitlab-self`) | `github` |
| `--host <호스트>` | 자가구축 GitLab 도메인 또는 URL (예: `gitlab.company.co.kr`) | 플랫폼 기본값 |
| `--name <키이름>` | 생성할 SSH 키 파일 이름 | `antigravity-github-signing-key` |
| `--title <제목>` | 웹 등록용 `Title` (생략 시 키 이름 기반 자동 제안) | 자동 제안 |
| `--email <이메일>` | 키 코멘트 및 Git 서명 이메일 | `git config user.email` |
| `--dir <디렉토리>` | SSH 키 저장 디렉토리 | `~/.ssh` |
| `--type <알고리즘>` | 키 알고리즘 (`ed25519`, `rsa`, `ecdsa`) | `ed25519` |
| `--passphrase <문구>` | 개인키 암호문구 (빈 값: AI Agent/자동화 환경용) | 빈 값 |
| `--force` | 동일 이름의 키 파일이 존재할 때 덮어쓰기 허용 | 비활성화 |
| `--non-interactive` | TUI 없이 CLI 모드로 결과 및 안내 즉시 출력 | 비활성화 |
| `--version` | 버전 정보 출력 후 종료 | - |
| `--help` | 도움말 출력 후 종료 | - |

### 3. CLI 사용 예시
```bash
# GitHub Dry-Run 미리보기
git-signkey --non-interactive --dry-run \
  --platform github \
  --name antigravity-github-signing-key \
  --email you@example.com

# 자가구축 GitLab Dry-Run 미리보기
git-signkey --non-interactive --dry-run \
  --platform gitlab-self \
  --host gitlab.company.co.kr \
  --name work-gitlab-signing-key \
  --email dev@company.co.kr
```

---

## 🌐 웹 플랫폼 등록 안내 요약

- **GitHub (`github.com`)**: `https://github.com/settings/ssh/new`
  - **주의**: `Key type`을 반드시 **`Signing Key`**로 선택해야 커밋에 `Verified` 배지가 표시됩니다.
- **GitLab.com (SaaS)**: `https://gitlab.com/-/user_settings/ssh_keys`
  - **주의**: `Usage type`에서 **`Signing`** 또는 **`Authentication & Signing`**을 선택하십시오.
- **GitLab Self-Hosted (자가구축)**: `https://<host>/-/user_settings/ssh_keys` (구버전 15.x 이하: `/-/profile/keys`)
  - GitLab 15.7 이상에서 SSH 커밋 서명 검증을 공식 지원합니다.

---

## ⚠️ Global Git 설정 시 주요 충돌 요소

1. **다중 계정·플랫폼 충돌**: GitHub와 사내 GitLab을 함께 사용하는 환경에서 단일 global `user.signingkey`를 지정하면 서명 실패/미인증이 발생합니다. → 저장소별 `--local` 설정 또는 `~/.gitconfig`의 `includeIf` 분기를 사용하십시오.
2. **OpenPGP(GPG) 설정 충돌**: `gpg.format`이 지정되지 않거나 `openpgp`인 상태에서 SSH 키 경로를 넣으면 오류가 발생합니다. → 반드시 `gpg.format = ssh`를 함께 설정하십시오.
3. **이메일 불일치**: `user.email`과 웹 계정에 등록·인증된 이메일이 다르면 `Unverified`로 표시됩니다.
4. **AI Agent / 컨테이너 환경 커밋 차단**: 키 파일이 존재하지 않는 환경에서 `commit.gpgsign = true`가 전역 상속되면 커밋이 실패합니다.
5. **외부 SSH Agent 충돌**: 1Password나 `ssh-agent`가 기본 키를 대신 선택할 수 있으므로 `user.signingkey`에 명시적 `.pub` 경로를 지정하십시오.

---

## 📄 라이선스 및 문의

- License: Apache License 2.0
- Author: `parkjunhong77@gmail.com`
- Issues: https://github.com/parkjunhong/shellscripts/issues
