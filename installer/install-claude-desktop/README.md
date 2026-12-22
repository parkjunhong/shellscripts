# 🚀 install-claude-desktop

Anthropic 공식 APT 저장소(`https://downloads.claude.ai/claude-desktop/apt/stable`) 및 macOS용 Homebrew Cask JSON 메타데이터(`https://formulae.brew.sh/api/cask/claude.json`)에서 사용 가능한 **Claude Desktop** 버전 목록을 조회하고, 운영체제(Linux / macOS) 및 CPU 아키텍처(`amd64`, `arm64`, `universal`)에 맞춰 설치·업그레이드·다운그레이드를 수행하는 크로스 플랫폼 CLI 설치 도구입니다.

---

## ✨ 주요 특징

1. **공식 APT 저장소 자동 감지 및 네이티브 업그레이드 (경로 A)**
   * Ubuntu / Debian 환경에서 `/etc/apt/sources.list`, `/etc/apt/sources.list.d/*.list`, `*.sources`(DEB822)에 공식 Claude Desktop APT 저장소가 활성화되어 있는 경우, 별도 `.deb` 다운로드 없이 해당 저장소 인덱스만 선택적으로 갱신한 뒤 `apt-get install`로 설치·업그레이드(`--only-upgrade`)·지정 버전 설치(`--allow-downgrades`)를 GPG 서명 검증과 함께 수행합니다.
   * 로컬 APT 캐시에 선택 버전이 없는 경우 자동으로 `.deb` 직접 다운로드 모드로 폴백합니다.
   * 구버전 선택 시 `apt-mark hold claude-desktop` 보류 안내 및 기존 `hold` 상태 경고를 제공합니다.
2. **직접 `.deb` 다운로드 및 SHA-256 검증 설치 (경로 B)**
   * 공식 APT 저장소가 미등록된 Debian/Ubuntu 환경에서는 `.deb` 패키지를 내려받아 SHA-256 해시 및 패키지 포맷 무결성을 검증한 뒤 `apt-get`으로 설치하고, 이후 자동 업그레이드를 위한 APT 저장소 등록 안내를 출력합니다.
3. **비-Debian Linux 추출 배치 지원**
   * RHEL, Rocky Linux, CentOS, Fedora, Arch Linux 등 비-Debian 배포판에서는 공식 지원 대상(Ubuntu 22.04+ / Debian 12+)이 아님을 안내한 뒤, `.deb` 내부 `data.tar.*`를 추출하여 `/opt/claude-desktop` 배치, `chrome-sandbox` 권한 설정, 아이콘 및 XDG 데스크톱 엔트리(`claude-desktop.desktop`), `/usr/local/bin/claude-desktop` 심볼릭 링크를 자동 구성합니다.
4. **macOS Universal `.zip` 자동 설치**
   * Cloudflare 차단이 적용된 `claude.ai/api` 엔드포인트를 우회하지 않고, 공개 Homebrew Cask JSON API에서 공식 `downloads.claude.ai` Universal `.zip` URL과 SHA-256 체크섬을 조회해 `/Applications/Claude.app` 배치 및 Gatekeeper 격리 속성 해제를 수행합니다.
   * 조회 실패 또는 과거 버전 요청 시 공식 다운로드 페이지(`https://claude.ai/download`)를 안내합니다.
5. **설치 버전 자동 감지 및 합리적 목록 필터링**
   * `dpkg-query`, `app.asar`, macOS `Info.plist`를 통해 현재 설치 버전을 감지하고 최신 버전과의 구간별 목록(기본 최대 5개, `--unlimited`로 전체 조회)과 `(latest)`, `(installed)`, `... (N개 버전 생략)` 정보를 직관적으로 표시합니다.
6. **실시간 진행 시각화 및 시뮬레이션 모드 (`--dry-run`)**
   * 원격 목록 조회 중 `stderr` TTY에 회전 스피너를 표시하고, `trap`으로 인터럽트·오류 시 스피너와 임시 디렉토리를 안전하게 정리합니다.
   * `--dry-run`과 환경변수 오버라이드(`CLAUDE_DESKTOP_FORCE_*`)로 시스템 변경 없이 전 플랫폼 경로를 사전 검증할 수 있습니다.

---

## ⚙️ 파라미터 명세

| 옵션 | 필수 여부 | 설명 |
| :--- | :---: | :--- |
| `--version <버전>` | 선택 | 원격 저장소에서 검색/기준으로 사용할 버전 식별자 (예: `19`, `19.39161`, `19.39161.7`). 생략 시 설치 상태에 따라 합리적인 최신 버전 목록을 제공 |
| `--version-matched` | 선택 | `--version` 값과 접두사 일치(`startsWith`)하는 버전군만 필터링 (반드시 `--version`과 함께 사용) |
| `--unlimited` | 선택 | 구간별 최대 5개 목록 제한을 해제하고 조건에 부합하는 전체 버전 목록을 출력 |
| `--dry-run` | 선택 | 실제 다운로드 및 시스템 설치를 진행하지 않고 실행 계획만 출력 |
| `--help` | 선택 | 도움말 출력 및 종료 |

> **주의**: 단축 옵션(`-v`, `-d`, `-h` 등)은 지원하지 않으며 정규 Long 옵션만 지원합니다.

---

## 🚀 사용 예시

```bash
# 1) 현재 설치 버전 및 APT 저장소 상태 확인 후 대화형 설치/업그레이드
install-claude-desktop

# 2) 특정 버전군(예: 19.39161.*)만 필터링하여 조회
install-claude-desktop --version 19.39161 --version-matched

# 3) 목록 개수 제한 없이 전체 버전 목록 확인
install-claude-desktop --unlimited

# 4) 실제 시스템 변경 없이 시뮬레이션 모드로 실행 계획 확인
install-claude-desktop --dry-run
CLAUDE_DESKTOP_FORCE_APT_REPO=true install-claude-desktop --dry-run
CLAUDE_DESKTOP_FORCE_DISTRO=rocky install-claude-desktop --dry-run
CLAUDE_DESKTOP_FORCE_OS=Darwin install-claude-desktop --dry-run
```

---

## 💻 설치 안내

### 1. `sciectl` 사전 설치 (미설치 환경)

`sciectl`이 설치되어 있지 않은 신규 환경에서는 아래 명령으로 `sciectl`(및 Bash 자동완성, `man` 페이지)을 먼저 시스템에 등록합니다.

```bash
download_dir="/tmp/sciectl-init"
mkdir -p "${download_dir}"

# 1) sciectl 다운로드 및 실행 권한 부여
curl -sfLo "${download_dir}/sciectl" https://raw.githubusercontent.com/parkjunhong/shellscripts/refs/heads/main/env/sciectl/sciectl
chmod +x "${download_dir}/sciectl"

# 2) sciectl 자체 명령으로 본체, Bash 자동완성, man 페이지(man1, man5) 일괄 설치 및 임시 디렉토리 정리
"${download_dir}/sciectl" install --tool env/sciectl --yes --force --no-update
rm -rf "${download_dir}"
```

### 2. `sciectl` 카탈로그를 통한 설치 (권장)
이 도구는 `env/catalogs/installer.catalog`의 `TOOLS`에 포함되어 있어 `sciectl`을 통해 일괄 설치할 수 있습니다.

```bash
sciectl install --catalog installer
```

### 3. `sciectl`을 통한 개별 도구 설치
`sciectl` 도구를 사용하여 개인 실행 경로(`~/.local/bin`) 또는 시스템 전역 경로에 간편하게 단독 설치할 수 있습니다. 설치 시 Bash 자동완성 스크립트 및 `man` 페이지도 시스템 표준 경로에 자동으로 등록됩니다.

```bash
# 개인 환경 설치 (~/.local/bin, 사용자 자동완성 등록)
sciectl install --tool installer/install-claude-desktop --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool installer/install-claude-desktop --target global
```
