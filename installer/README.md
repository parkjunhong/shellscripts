# installer

Google Antigravity Core CLI, Antigravity IDE, Albert 등 다양한 프로그램의 설치 및 환경 구성을 지원하는 도구 모음 디렉토리입니다.

---

## 🛠️ 제공 도구 목록

| 도구명 | Canonical 경로 | 주요 기능 및 특징 | Bash 자동완성 | 개별 문서 |
| :--- | :--- | :--- | :---: | :---: |
| **install-antigravity-x64** | [`install-antigravity-x64/`](install-antigravity-x64/install-antigravity-x64) | Antigravity Core/CLI x64 버전 설치 도구 (공식 저장소 버전 목록 동적 조회, 대화형 선택 설치, 데스크톱 바로가기/심볼릭 링크 등록, Dry-run 지원) | ✅ 지원 | [상세보기](install-antigravity-x64/README.md) |
| **install-antigravity-ide** | [`install-antigravity-ide/`](install-antigravity-ide/install-antigravity-ide) | Antigravity IDE 설치 도구 (공식 저장소 2.x+ 버전 동적 조회, Electron 샌드박스 보안 설정, 데스크톱 바로가기 등록, Dry-run 지원) | ✅ 지원 | [상세보기](install-antigravity-ide/README.md) |
| **install-claude-desktop** | [`install-claude-desktop/`](install-claude-desktop/install-claude-desktop) | Anthropic Claude Desktop 크로스 플랫폼 설치 도구 (공식 APT 저장소 감지 시 네이티브 `apt-get` 업그레이드, 미등록 시 `.deb` SHA-256 검증 설치, 비-Debian `/opt` 추출, macOS Universal `.zip` 설치, Dry-run 지원) | ✅ 지원 | [상세보기](install-claude-desktop/README.md) |
| **install-albert-with-socket** | [`install-albert-with-socket/`](install-albert-with-socket/install-albert-with-socket) | Albert 런처 및 Wayland IPC Socket 토글 설치 도구 (공식 OBS 저장소 연동, Ubuntu 버전 자동 감지, Wayland 고속 IPC 소켓 토글러 생성, GNOME 단축키 연동 가이드, Dry-run 지원) | ✅ 지원 | [상세보기](install-albert-with-socket/README.md) |
| **install-maven** | [`install-maven/`](install-maven/install-maven) | Apache Maven 버전별 조회/설치 도구 (Maven Central / Apache CDN / Archive 동적 버전 조회, SHA-512 무결성 검증, 프리릴리스 필터, Dry-run 지원) | ✅ 지원 | [상세보기](install-maven/README.md) |
| **install-marktext** | [`install-marktext/`](install-marktext/install-marktext) | MarkText Markdown 에디터 크로스 플랫폼 설치 도구 (Linux RHEL/Rocky/Arch/Ubuntu & macOS 지원, 설치 버전 자동 감지 및 업그레이드 제안, SHA-256 무결성 검증, 프리릴리스 필터, Dry-run 지원) | ✅ 지원 | [상세보기](install-marktext/README.md) |

---

## 📁 디렉토리 구조

```plaintext
installer/
├── README.md
├── install-albert-with-socket/
│   ├── README.md
│   ├── install-albert-with-socket
│   └── install-albert-with-socket.completion
├── install-antigravity-ide/
│   ├── README.md
│   ├── install-antigravity-ide
│   └── install-antigravity-ide.completion
├── install-antigravity-x64/
│   ├── README.md
│   ├── install-antigravity-x64
│   └── install-antigravity-x64.completion
├── install-claude-desktop/
│   ├── README.md
│   ├── install-claude-desktop
│   ├── install-claude-desktop.completion
│   └── man/
│       └── man1/
│           └── install-claude-desktop.1
├── install-marktext/
│   ├── README.md
│   ├── install-marktext
│   ├── install-marktext.completion
│   └── man/
│       └── man1/
│           └── install-marktext.1
└── install-maven/
    ├── README.md
    ├── install-maven
    └── install-maven.completion
```

---

## 🛠️ 공통 설치 안내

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

### 2. 도구 설치

`sciectl` 도구를 사용하여 원격 저장소 `clone` 없이 카탈로그 일괄 설치 또는 개별 도구 설치를 수행할 수 있습니다. 설치 시 Bash 자동완성 스크립트도 시스템 표준 경로에 자동으로 등록됩니다.

```bash
# 1. 카탈로그 일괄 설치 (개인 환경 ~/.local/bin)
sciectl install --catalog installer --target local

# 2. 개별 도구 설치 (개인 환경 ~/.local/bin, 사용자 자동완성 등록)
sciectl install --tool installer/install-albert-with-socket --target local
sciectl install --tool installer/install-antigravity-ide --target local
sciectl install --tool installer/install-antigravity-x64 --target local
sciectl install --tool installer/install-claude-desktop --target local
sciectl install --tool installer/install-marktext --target local
sciectl install --tool installer/install-maven --target local

# 3. 개별 도구 설치 (시스템 전역 /usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool installer/install-albert-with-socket --target global
sciectl install --tool installer/install-antigravity-ide --target global
sciectl install --tool installer/install-antigravity-x64 --target global
sciectl install --tool installer/install-claude-desktop --target global
sciectl install --tool installer/install-marktext --target global
sciectl install --tool installer/install-maven --target global
```
