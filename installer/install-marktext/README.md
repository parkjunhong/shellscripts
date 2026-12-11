# 🚀 install-marktext

MarkText 공식 GitHub Releases(`https://github.com/marktext/marktext/releases`)에서 사용 가능한 **MarkText Markdown 에디터** 버전 목록을 동적으로 조회하고, 현재 시스템에 설치된 버전과 비교하여 업그레이드를 제안하는 크로스 플랫폼(Linux: RHEL/Rocky/Arch/Ubuntu, macOS) Bash CLI 설치 도구입니다.

---

## ✨ 주요 특징

1. **멀티 OS · Linux 배포판별 최적 패키지 자동 선택 및 설치**
   * **Ubuntu / Debian**: 공식 `.deb` 패키지 우선 설치 (`apt-get install` / `dpkg -i`), 구버전 `.deb` 미제공 시 `.tar.gz` 자동 폴백.
   * **RHEL / Rocky Linux / AlmaLinux / Fedora / CentOS**: 공식 `.rpm` 패키지 우선 설치 (`dnf install` / `yum localinstall` / `rpm -Uvh`), 구버전 `.rpm` 미제공 시 `.tar.gz` 자동 폴백.
   * **Arch Linux 및 기타 Linux**: 공식 `.tar.gz` 아카이브를 `/opt/marktext`에 배치하고 `chrome-sandbox` 보안 권한(`4755`), `/usr/local/bin/marktext` 심볼릭 링크, `app.asar` 기반 PNG 아이콘 추출 및 XDG 데스크톱 엔트리(`marktext.desktop`)를 자동 구성.
   * **macOS (Apple Silicon `arm64` & Intel `x64`)**: `.dmg` 디스크 이미지 마운트(`hdiutil attach`), `ditto`를 통한 `/Applications/MarkText.app` 안전 복사, Gatekeeper 격리 속성 해제(`xattr -cr`), `/usr/local/bin/marktext` CLI 심볼릭 링크 자동 생성.
2. **현재 설치 버전 자동 감지 및 업그레이드 제안**
   * `dpkg-query`, `rpm`, `pacman`, `/opt/marktext/resources/app.asar`, macOS `Info.plist`를 순차적으로 점검하여 현재 설치된 버전을 자동 탐지합니다.
   * 원격 최신 릴리스와 SemVer 비교를 수행하여 신규 버전이 있는 경우 **업그레이드 권장 배너(`v<현재> --> v<최신>`)**를 표시합니다.
   * 목록에 `(latest)`, `(installed)`, `(latest, installed)`, `(pre-release)` 라벨을 표시하고 생략 구간을 `... (<N>개 버전 생략)`으로 안내합니다.
3. **SHA-256 체크섬 및 포맷 무결성 검증**
   * 릴리스에 포함된 `SHA256SUMS.txt`를 자동으로 내려받아 다운로드 파일의 SHA-256 해시를 대조하고, 패키지 형식별 무결성(`dpkg-deb`, `rpm`, `tar`, `hdiutil`, `unzip`)을 검증합니다.
4. **유연한 버전 필터링 및 프리릴리스 지원**
   * `--version`, `--version-matched`, `--unlimited` 옵션으로 원하는 버전군을 빠르게 찾을 수 있습니다.
   * 기본 목록에는 정식 릴리스만 표시하며, `--pre-release` 옵션을 통해 `rc`, `beta`, `alpha` 버전도 조회·설치할 수 있습니다.
5. **시뮬레이션 모드 (`--dry-run`) 및 실시간 진행 시각화**
   * 실제 다운로드 및 시스템 변경 없이 실행될 명령과 대상 경로를 사전 검증할 수 있습니다. (`MARKTEXT_FORCE_OS`, `MARKTEXT_FORCE_DISTRO`, `MARKTEXT_FORCE_ARCH`, `MARKTEXT_FORCE_INSTALLED_VERSION` 환경변수로 타 플랫폼 시뮬레이션 가능)
   * 원격 API 조회 및 해시 검증 중 `stderr` TTY에 회전 스피너를 출력하며, 중단/오류 시 `trap`으로 임시 파일과 마운트를 안전하게 정리합니다.

---

## ⚙️ 파라미터 명세

| 옵션 | 필수 여부 | 설명 |
| :--- | :---: | :--- |
| `--version <버전>` | 선택 | 원격 저장소에서 검색/기준으로 사용할 버전 식별자 (예: `0.24`, `0.24.0`, `0.24.0-rc.3`). 생략 시 설치 상태에 따라 합리적인 최신 버전 목록을 제공 |
| `--version-matched` | 선택 | `--version` 값과 접두사 일치(`startsWith`)하는 버전군만 필터링 (반드시 `--version`과 함께 사용) |
| `--pre-release` | 선택 | `rc`, `beta`, `alpha` 등 프리릴리스 버전도 목록에 포함 |
| `--unlimited` | 선택 | 구간별 최대 5개 목록 제한을 해제하고 조건에 부합하는 전체 버전 목록을 출력 |
| `--dry-run` | 선택 | 실제 다운로드 및 시스템 설치를 진행하지 않고 실행 계획만 출력 |
| `--help` | 선택 | 도움말 출력 및 종료 |

> **주의**: 단축 옵션(`-v`, `-d`, `-h` 등)은 지원하지 않으며 Long 옵션만 지원합니다.

---

## 🚀 사용 예시

```bash
# 1) 현재 설치 버전 비교·업그레이드 제안 확인 및 대화형 선택 설치
install-marktext

# 2) 특정 버전군(예: 0.24.*)만 필터링하여 조회
install-marktext --version 0.24 --version-matched

# 3) 프리릴리스(RC, Beta 등) 포함 전체 버전 목록 조회
install-marktext --pre-release --unlimited

# 4) 실제 설치 없이 시뮬레이션 모드로 확인
install-marktext --dry-run
install-marktext --version 0.24.0 --dry-run

# 5) 타 OS/배포판 환경 시뮬레이션 예시 (Dry-run)
MARKTEXT_FORCE_OS=Darwin MARKTEXT_FORCE_ARCH=arm64 install-marktext --dry-run
MARKTEXT_FORCE_OS=Linux MARKTEXT_FORCE_DISTRO=rocky install-marktext --dry-run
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

`sciectl` 도구를 사용하여 개인 실행 경로(`~/.local/bin`) 또는 시스템 전역 경로에 간편하게 단독 설치할 수 있습니다. 설치 시 Bash 자동완성 스크립트와 `man` 페이지도 시스템 표준 경로에 자동으로 등록됩니다.

```bash
# 개인 환경 설치 (~/.local/bin, 사용자 자동완성 및 man 페이지 등록)
sciectl install --tool installer/install-marktext --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 및 man 페이지 등록)
sciectl install --tool installer/install-marktext --target global
```
