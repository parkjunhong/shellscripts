# 🌐 Environment & Package Provisioning (`env/`)

리눅스 서버(Ubuntu 24+, Rocky Linux 9+, RHEL 9+, CentOS Stream 9+) 및 macOS(MacBook, MacBook Pro - Homebrew 기반)의 초기 운영/개발 환경 구축, 패키지 설치, Sudoers 권한 구성(Linux), 커스텀 CLI 도구 배포, 그리고 SSH 공개키 등록을 패키지 매니저(`dnf`, `apt`, `brew`) 방식으로 일괄 제어하는 카테고리입니다.

핵심 CLI/TUI 도구인 [**`sciectl`**](https://github.com/parkjunhong/sciectl#readme)(Script, Command, Installer & Environment Controller)과 선언형 카탈로그 매니페스트(`catalogs/*.catalog`), 소프트웨어 인스톨러(`installers/*.sh`), 사후 구성 명령어(`commands/*.sh`), SSH 공개키(`keys/*.pub`)로 구성되어 있습니다. OS별로 카탈로그를 분리하지 않고 단일 카탈로그 체계로 동작하며, 엔진이 대상 OS(Linux vs macOS)를 자동 판별하여 필요한 컴포넌트만 지능적으로 선택 설치/제외합니다.

---

## 🛠️ 제공 도구 목록

| 도구명 | Canonical 경로 | 주요 기능 및 특징 | Bash 자동완성 | 개별 문서 |
| :--- | :--- | :--- | :---: | :---: |
| **sciectl** | [`sciectl/`](sciectl/sciectl.release) | 목적별 환경 카탈로그(`@catalog`) 상속·병합, 8단계 트랜잭션 파이프라인, 4탭 Interactive TUI 기반 Go 정적 바이너리 통합 프로비저닝 도구 (외부 저장소 릴리스 연동) | ✅ 지원 | [외부 저장소](https://github.com/parkjunhong/sciectl#readme) |

---

## 📦 제공 카탈로그 (`env/catalogs/`)

| 카탈로그 ID | 상속(`INCLUDES`) | 설명 | 주요 포함 컴포넌트 |
| :--- | :---: | :--- | :--- |
| **`default-server`** | - | 기본 서버 운영 환경 설치 | `curl`, `vim`, `jq`, `firewalld`, `scriptctl`, `vim-cli`, `sudoers-cli`, `disk-size`, `temurin-25-jdk`, `htop` |
| **`default-devops`** | `default-server` | 기본 개발/빌드/배포 환경 | `git`, `maven-3.9.15`, `build-mvn-package`, `git-*` 도구 모음, `clean-project`, `diff-file`, `install-docker-dev-config` |
| **`docker`** | - | Docker CE 및 컨테이너 관리 도구 | `docker/install-docker`, `setup-compose-service`, `setup-docker-compose`, `dknetcli`, `dkcontls` |
| **`network`** | - | 방화벽 및 네트워크 관리 도구 | `fwc-cli`, `fwc-docker-policy`, `add-vlan-routes`, `mtr-netstat-conns`, `firewall-cmd-set-priority` |
| **`gitlab`** | - | GitLab 그룹/프로젝트 일괄 Clone | `gitlab-clone`, `clone-gitlab-projects` |
| **`git`** | - | Git 관련 도구 모음 | `git-branch`, `git-commit`, `git-config`, `git-ff-sync`, `git-getpr`, `git-init`, `git-log-abbr`, `git-log-all`, `git-merge`, `git-modify`, `git-mrq`, `git-pull`, `git-pull-all`, `git-push-after-sync`, `git-push-all`, `git-status-all`, `git-tags` |
| **`ai-agent`** | - | AI Agent Skill & Rule 관리 | `asr-cli` 및 기본 서버 패키지/Sudoers |
| **`installer`** | - | 프로그램 설치 스크립트 지원 | `install-albert-with-socket`, `install-antigravity-ide`, `install-antigravity-x64` |
| **`security`** | - | Security 관련 기능 제공 | `authelia-crypto-hash`, `ssl-del`, `ssl-inst` |
| **`powerdns`** | - | PowerDNS 관리 도구 설치 | `powerdns/pdns-versions` |
| **`nginx`** | - | Nginx 관리 도구 설치 | `nginx/ngxconf-ctl` |
| **`install-lets-encrypt-certificate`** | - | Let's Encrypt 인증서 배포 지원 | `letsencrypt` SSH RSA 공개키 등록 |

---

## 📂 디렉토리 구조

```text
env/
├── README.md                                               # 환경 프로비저닝 카테고리 종합 안내 (본 문서)
├── sciectl/
│   └── sciectl.release                                     # 외부 GitHub Releases(Go 버전) 연동 매니페스트 (sciectl)
├── catalogs/
│   ├── catalogs.ini                                        # 카탈로그 마스터 인덱스
│   ├── default-server.catalog                              # 기본 서버 환경 매니페스트
│   ├── default-devops.catalog                              # DevOps 빌드/배포 환경 매니페스트 (default-server 상속)
│   ├── docker.catalog                                      # Docker 엔진 및 유틸리티 매니페스트
│   ├── network.catalog                                     # 네트워크 및 방화벽 매니페스트
│   ├── gitlab.catalog                                      # GitLab Clone 환경 매니페스트
│   ├── git.catalog                                         # Git 도구 모음 매니페스트
│   ├── ai-agent.catalog                                    # AI Agent (asr-cli) 매니페스트
│   ├── installer.catalog                                   # 프로그램 설치 스크립트 매니페스트
│   ├── security.catalog                                    # Security 관련 매니페스트
│   ├── powerdns.catalog                                    # PowerDNS 관리 도구 매니페스트
│   ├── nginx.catalog                                       # Nginx 관리 도구 매니페스트
│   └── install-lets-encrypt-certificate.catalog            # Let's Encrypt 인증서 배포용 공개키 매니페스트
├── installers/
│   ├── install-htop.sh                                     # EPEL/Universe 저장소 구성 및 htop 설치 모듈
│   ├── install-maven-3.9.15.sh                             # Apache Maven 3.9.15 바이너리(/opt) 설치 모듈
│   └── install-temurin-25-jdk.sh                           # Adoptium Temurin 25 JDK 저장소 및 패키지 설치 모듈
├── commands/
│   └── firewall-cmd-set-priority.sh                        # Firewalld 구동 검증 및 Zone 우선순위 설정 모듈
└── keys/
    ├── letsencrypt.pub                                     # Let's Encrypt 배포용 RSA 공개키
    └── ymtech-internal.pub                                 # 사내 표준 관리용 RSA 공개키
```

---

## 🛠️ 공통 설치 안내

### 0. 시스템 요구사항 (Prerequisites)

- **실행 바이너리**: `sciectl`은 Go 기반 무의존 단일 정적 바이너리(`CGO_ENABLED=0`)로 제공되며 별도의 Python 런타임이나 동적 라이브러리가 필요하지 않습니다 (`linux/amd64`, `linux/arm64`, `darwin/arm64`, `darwin/amd64` 지원).
- **Linux**: Ubuntu 24.04+, Rocky Linux 9+, RHEL 9+, CentOS Stream 9+, Arch Linux (`bash`, `curl` 기본 제공)
- **macOS**: macOS 13+ (Ventura, Sonoma, Sequoia 등)
  - **패키지 관리자**: [Homebrew](https://brew.sh) 설치 필수 (`brew`)
  - **Bash 자동완성 (선택)**: `brew install bash-completion@2`
  - **셸 환경 제약**: 환경 설정은 `$HOME/.bash_profile`에 단독 적용됩니다 (`$HOME/.bashrc` 연동 체이닝 없음).

---

### 1. 신규 환경에서 원격 다운로드 및 초기 등록 절차

저장소 전체를 Clone하지 않은 신규 서버 환경에서는 아래 1줄 부트스트랩 명령을 실행하면 현재 OS/아키텍처에 맞는 Go 정적 바이너리 `sciectl`(및 Bash 자동완성, `man1`/`man5` 매뉴얼)이 `SHA256SUMS` 무결성 검증을 거쳐 자동으로 등록됩니다.

```bash
# 사용자 로컬 설치 (~/.local/bin/sciectl + completion + man1/man5)
curl -fsSL https://raw.githubusercontent.com/parkjunhong/sciectl/main/scripts/install-sciectl.sh | bash

# 시스템 전역 설치 (/usr/local/bin/sciectl)
curl -fsSL https://raw.githubusercontent.com/parkjunhong/sciectl/main/scripts/install-sciectl.sh | bash -s -- --target global
```

설치가 완료된 이후에는 아래와 같이 `sciectl` 명령어를 이용하여 목적별 카탈로그 또는 개별 도구를 설치할 수 있습니다.

```bash
# 4탭 통합 TUI 대시보드 실행
sciectl

# 또는 특정 카탈로그 지정 일괄 설치
sciectl install --catalog default-server,docker
```

---

### 2. 로컬 저장소(`shellscripts`) Clone 환경에서의 실행

저장소가 이미 로컬에 Clone되어 있는 경우, `--local --repo-dir` 옵션을 지정하여 로컬 카탈로그·도구 레지스트리를 기준으로 조회 및 설치를 수행할 수 있습니다.

```bash
# 로컬 레지스트리 기준 전체 카탈로그·컴포넌트 조회
sciectl list --type all --local --repo-dir /path/to/shellscripts

# 로컬 레지스트리 기준 특정 카탈로그 Dry-Run 미리보기
sciectl install --catalog default-server --local --repo-dir /path/to/shellscripts --dry-run
```
