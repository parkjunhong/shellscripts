# sciectl

**`sciectl` (Script, Command, Installer & Environment Controller)**은 리눅스 패키지 매니저(`dnf`, `apt`, `pacman`) 및 macOS 패키지 매니저(`brew`)와 동일한 방식으로 목적별 환경 카탈로그(`@catalog`) 및 개별 컴포넌트(커스텀 CLI 도구, 인스톨러, 사후 명령어, Sudoers 권한, SSH 공개키)를 단일 트랜잭션 파이프라인으로 일괄 설치·관리하는 통합 프로비저닝 CLI 도구입니다.

---

## ✨ 주요 특징

- **단일 카탈로그 기반 다중 OS 선택적 설치 (Multi-OS Selective Provisioning)**:
  - 카탈로그 매니페스트(`*.catalog`)를 OS별로 쪼개지 않고 단일 정의를 유지합니다.
  - 실행 엔진이 현재 대상 OS(Linux vs macOS)를 자동 판별하여, 해당 OS 환경에 적합한 항목만 지능적으로 선택 설치하거나 제외(Skip)합니다.
    - **Linux**: `apt`/`dnf`/`pacman` 패키지 관리, Sudoers NOPASSWD 병합, `$HOME/.bashrc`에 환경 설정 적용
    - **macOS (Darwin)**: `Homebrew(brew)` 패키지 관리, Sudoers 자동 건너뜀, `$HOME/.bash_profile`에 단독 환경 설정 적용 (`.bashrc` 체이닝 일체 배제), Python 3.8+ (Stdlib-only) 기반
- **패키지 매니저형 다중 카탈로그 트랜잭션 (`install`)**: 1개 이상의 카탈로그(예: `--catalog default-server,docker,network`)를 동시에 지정하면 상위 상속(`INCLUDES`)까지 자동으로 해석·병합·중복 제거한 뒤, 실행 전 **Transaction Summary(실행 계획 요약표)**를 출력하고 단 1회 확인으로 일괄 실행합니다.
- **선언형 카탈로그 및 논리 식별자 해석**: 전체 URL을 하드코딩하지 않고 `git/git-commit`, `temurin-25-jdk`, `ymtech-internal`과 같은 논리 식별자만으로 로컬 저장소(`--local`) 또는 원격 GitHub 저장소(`--remote`)에서 자원을 자동 탐색합니다.
- **엄격한 의존성 순서 보장 (8단계 파이프라인)**:
  1. `sudoers` (`/etc/sudoers.d/user-<계정>` 병합·정렬 및 `visudo -c` 사전 검증, macOS는 안전하게 건너뜀)
  2. `remove-packages` (패키지별 실제 설치 여부 검사 후 존재 시 삭제, 미존재 시 건너뜀)
  3. `install-packages` (미설치 OS 패키지 일괄 설치 — 필요 시에만 패키지 인덱스 업데이트 1회 수행, OS 미지원 패키지는 자동 제외)
  4. `default-opts` (`~/.local/bin` PATH 등록, Git 브랜치 프롬프트, `vimrc` 설정 — Linux: `$HOME/.bashrc`, macOS: `$HOME/.bash_profile` 단독)
  5. `installers` (`env/installers/` 소프트웨어 설치 스크립트 보안 검증 및 실행 — Linux: deb/rpm, macOS: brew cask/formula)
  6. `tools` (CLI 도구 + `.completion` 자동완성 + `man` 매뉴얼 페이지 자동 설치 및 구버전 `.sh` 정리)
  7. `commands` (`env/commands/` 시스템 사후 구성 명령어 실행 — Linux 전용 방화벽 등은 macOS에서 자동 건너뜀)
  8. `ssh-key` (`~/.ssh/authorized_keys` Base64 본문 중복 검사 후 등록)
- **대화형(TUI) 및 무인 자동화(`--yes`) 하이브리드 지원**: 인자 없이 실행하면 동적 ASCII 테이블 기반 다중 카탈로그/단계 선택 메뉴를 제공하며, `--yes` 지정 시 모든 확인 프롬프트를 자동 승인하여 무인 프로비저닝을 수행합니다.
- **사전 무결성 검증 기반 원자적 자가 업데이트 (Pre-flight Self-Update)**:
  - 스크립트 실행 시 원격 GitHub 저장소의 최신 코드와 자동 비교하여, 변경 감지 시 Python 구문 검증(`compile`)을 거쳐 원자적으로 교체(`os.replace`)하고 즉시 재실행(`os.execv`)합니다.
  - (기존 Bash 버전 `sciectl`에서 Python 3 버전으로 최초 전환 시에는 `sciectl install --tool env/sciectl --no-update` 실행으로 교체할 수 있습니다.)
  - 로컬 Git 개발 작업 트리 내부 실행 시 소스 코드 유실 방지를 위해 자동 비활성화되며, `--no-update` 옵션 및 `SCIECTL_AUTO_UPDATE=false` 환경변수로 세밀하게 제어할 수 있습니다.
  - 본체 스크립트 교체 시 자동완성(`.completion`) 파일도 함께 동반 현행화됩니다.

---

## ⚙️ 파라미터 명세

### 1. 서브커맨드 (Commands)

| 명령어 | 설명 |
| :--- | :--- |
| `install` | 카탈로그 또는 개별 컴포넌트(도구/인스톨러/커맨드/SSH키) 설치 (기본 명령어, 생략 가능) |
| `update` | 설치된 CLI 도구(`--tool`) 및 등록된 SSH 공개키(`--ssh-key`) 최신 버전 업데이트 |
| `remove` | 설치된 CLI 도구(연관 `.completion`, `man` 포함) 및 등록된 SSH 공개키 제거 |
| `list` | 제공되는 카탈로그, 커스텀 CLI 도구, 인스톨러, 사후 명령어, SSH 공개키 목록 조회 |
| `info` | 특정 카탈로그 또는 개별 컴포넌트(도구/인스톨러/커맨드/SSH키)의 상세 구성 내역 및 개요 설명 조회 |
| `refresh` | Bash 자동완성(`<TAB>`)용 카탈로그 및 컴포넌트 캐시 즉시 최신화 (`--local`/`--remote`) |

### 2. 주요 옵션 (Long Option 전용)

| 서브커맨드 | 옵션 | 필수 여부 | 설명 |
| :--- | :--- | :---: | :--- |
| **`install`** | `--catalog <ID[,ID2...]>` | 선택 | 설치할 카탈로그 ID 지정 (복수 지정 또는 콤마 구분, 생략 시 대화형 선택) |
| | `--tool <CAT/NAME[,...]>` | 선택 | 특정 커스텀 CLI 도구 단독/추가 설치 (예: `git/git-commit`) |
| | `--installer <NAME[,...]>` | 선택 | 특정 인스톨러 단독/추가 실행 (예: `install-temurin-25-jdk,install-htop`) |
| | `--command <NAME[,...]>` | 선택 | 특정 사후 구성 명령어 단독/추가 실행 (예: `firewall-cmd-set-priority`) |
| | `--ssh-key <NAME[,...]>` | 선택 | 특정 SSH 공개키 단독/추가 등록 (예: `ymtech-internal,letsencrypt`) |
| | `--only <STEPS>` | 선택 | 지정한 단계만 선택 실행 (`sudoers`, `remove-packages`, `install-packages`, `default-opts`, `installers`, `tools`, `commands`, `ssh-key`) |
| | `--skip <STEPS>` | 선택 | 지정한 단계를 제외하고 실행 (콤마 구분) |
| | `--user <USERNAME>` | 선택 | `sudoers` 등록 대상 사용자 계정 지정 (미지정 시 프롬프트 또는 `$USER`) |
| | `--target <local\|global>` | 선택 | CLI 도구 설치 범위 (`local`: `~/.local/bin`, `global`: `/usr/local/bin`, 기본값: `local`) |
| | `--local` / `--remote` | 선택 | 로컬 저장소 파일 우선 사용 또는 원격 GitHub 저장소 사용 (기본값: 원격 GitHub 최신 정보 사용) |
| | `--yes` | 선택 | 모든 확인 프롬프트(`y/n`) 및 덮어쓰기 자동 승인 |
| | `--force` | 선택 | 기존 설치된 CLI 도구/자동완성 파일 확인 없이 강제 업데이트 |
| | `--dry-run` | 선택 | 실제 설치 없이 병합된 트랜잭션 실행 계획(Transaction Summary)만 출력 |
| | `--all` | 선택 | 선택한 카탈로그의 모든 단계 및 기본 환경 3종 설정 적용 |
| | `--no-default-opts` | 선택 | 기본 환경 3종(`~/.local/bin` PATH, Git 프롬프트, `vimrc`) 설정 생략 |
| **`list`** | `--type <TYPE>` | 선택 | 조회 대상 유형 (`all`, `catalogs`, `tools`, `installers`, `commands`, `keys`, 기본값: `catalogs`, `--installed` 시 `all`) |
| | `--installed` | 선택 | 원격 비교 없이 현재 시스템에 설치된 CLI 도구 및 등록된 SSH 공개키 목록만 즉시 조회 |
| | `--tool <NAME[,...]>` | 선택 | `--installed` 조회 시 특정 CLI 도구만 필터링 (예: `git-commit` 또는 `git/git-commit`) |
| | `--ssh-key <NAME[,...]>` | 선택 | `--installed` 조회 시 특정 SSH 공개키만 필터링 |
| | `--target <local\|global>` | 선택 | `--installed` 조회 시 범위 필터 (`local` 또는 `global`) |
| | `--orderby <ORDER>` | 선택 | `--installed` 전용 정렬 기준 (`Type` 오름차순 최우선 정렬 후 적용: `id`, `id/asc`, `id/desc`, `time`, `time/asc`, `time/desc`, 기본값: `id`) |
| **`update`** | `--catalog <ID[,ID2...]>` | 선택 | 지정 카탈로그 내 설치된 도구/SSH키만 업데이트 (옵션 생략 시 설치된 항목 대화형 선택) |
| | `--tool <CAT/NAME[,...]>` | 선택 | 설치된 특정 CLI 도구 업데이트 (예: `git/git-commit` 또는 `git-commit`) |
| | `--ssh-key <NAME[,...]>` | 선택 | 등록된 SSH 공개키를 저장소 최신 내용으로 교체 업데이트 |
| | `--target <local\|global>` | 선택 | 조회/업데이트 범위 필터 (`local` 또는 `global`) |
| | `--yes` / `--force` / `--dry-run` | 선택 | 자동 승인, 강제 덮어쓰기, 시뮬레이션 실행 |
| **`remove`** | `--catalog <ID[,ID2...]>` | 선택 | 지정 카탈로그 내 설치된 도구/SSH키만 제거 (옵션 생략 시 설치된 항목 대화형 선택) |
| | `--tool <CAT/NAME[,...]>` | 선택 | 설치된 특정 CLI 도구 및 연관 `.completion`/`man` 파일 제거 |
| | `--ssh-key <NAME[,...]>` | 선택 | `authorized_keys`에서 등록된 특정 SSH 공개키 제거 |
| | `--target <local\|global>` | 선택 | 조회/제거 범위 필터 (`local` 또는 `global`) |
| | `--yes` / `--dry-run` | 선택 | 자동 승인, 삭제 대상 시뮬레이션 출력 |
| **`info`** | `--catalog <ID[,ID2...]>` | 조건부 | 상세 내역을 조회할 카탈로그 ID (콤마 구분 복수 지정 가능) |
| | `--tool <CAT/NAME[,...]>` | 조건부 | 특정 CLI 도구 상세 정보 및 설명 조회 (예: `sciectl`, `utils/scriptctl`) |
| | `--installer <NAME[,...]>` | 조건부 | 특정 인스톨러 상세 정보 및 설명 조회 (예: `install-htop`) |
| | `--command <NAME[,...]>` | 조건부 | 특정 사후 구성 명령어 상세 정보 및 설명 조회 (예: `firewall-cmd-set-priority`) |
| | `--ssh-key <NAME[,...]>` | 조건부 | 특정 SSH 공개키 상세 정보 및 설명 조회 (예: `ymtech-internal`) |
| | `--local` / `--remote` | 선택 | 로컬 저장소 기준 또는 원격 GitHub 저장소 기준 조회 |
| | | | *※ `--catalog`, `--tool`, `--installer`, `--command`, `--ssh-key` 중 1개 이상 지정 필요* |
| **공통** | `--rebuild` | 선택 | 설치된 도구의 구성/경로 보정 체인 실행 (`--target local` 도구의 전역 completion 사용자 경로 이관 등) |
| | `--no-update` | 선택 | 스크립트 실행 시 원격 GitHub 최신 코드 자가 업데이트(Self-Update) 건너뛰기 |
| | `--force-update` | 선택 | 원격 GitHub 저장소 최신 버전으로 강제 자가 업데이트 수행 |
| | `--version` | 선택 | `sciectl` 버전 정보 출력 |
| | `--help` | 선택 | 전체 또는 서브커맨드별 상세 도움말 출력 |

---

## 🚀 사용 예시

```bash
# 1. 대화형(Interactive) 모드 실행 (다중 카탈로그 번호 및 단계 선택)
sciectl

# 2. 전체 카탈로그 및 컴포넌트 목록 조회
sciectl list --type all

# 3. 커스텀 CLI 도구 목록만 조회 및 현재 시스템에 설치된 항목 즉시 조회
sciectl list --type tools
sciectl list --installed
sciectl list --installed --tool git-commit,net/sshctl
sciectl list --installed --orderby time/desc
sciectl list --type tools --installed --target local --orderby id/desc

# 4. 특정 카탈로그(상속 포함) 상세 구성 요소 확인
sciectl info --catalog default-devops

# 5. 개별 컴포넌트(도구/인스톨러/커맨드/키) 상세 정보 조회 (설명, 문서)
sciectl info --tool sciectl
sciectl info --installer install-htop --command firewall-cmd-set-priority
sciectl info --ssh-key ymtech-internal
sciectl info --catalog default-server --tool utils/scriptctl

# 6. 다중 카탈로그 시뮬레이션(Dry-run) 및 무인 일괄 설치
sciectl install --catalog default-server,docker,network --dry-run
sciectl install --catalog default-server,docker,network --user parkjunhong --yes

# 7. 카탈로그 내 특정 단계만 선택 실행
sciectl install --catalog default-devops --only tools,installers

# 8. 카탈로그 없이 개별 인스톨러나 커스텀 도구만 단독 설치 (dnf/apt/pacman 스타일)
sciectl install --installer install-temurin-25-jdk,install-htop --tool git/git-commit,net/fwc-cli

# 9. 설치된 도구 및 SSH 키 대화형 업데이트 / 제거 (번호 또는 all 선택)
sciectl update
sciectl remove

# 10. 특정 도구/SSH 키 지정 업데이트 및 제거 시뮬레이션
sciectl update --tool git/git-commit --yes
sciectl remove --tool git/git-commit --dry-run
sciectl remove --ssh-key ymtech-internal --yes
```

---

## 💻 설치 안내

### 1. 신규 환경에서 원격 다운로드 및 초기 등록 (권장)
저장소 전체를 `clone`하지 않은 환경에서는 아래 명령으로 `sciectl` 본체, Bash 자동완성(`.completion`) 및 `man` 매뉴얼 페이지(`man1`, `man5`)를 한 번에 설치할 수 있습니다.

```bash
download_dir="/tmp/sciectl-init"
mkdir -p "${download_dir}"

# 1) sciectl 다운로드 및 실행 권한 부여
curl -sfLo "${download_dir}/sciectl" https://raw.githubusercontent.com/parkjunhong/shellscripts/refs/heads/main/env/sciectl/sciectl
chmod +x "${download_dir}/sciectl"

# 2) sciectl 자체 명령으로 본체, Bash 자동완성, man 페이지 일괄 설치 및 임시 디렉토리 정리
"${download_dir}/sciectl" install --tool env/sciectl --yes --force --no-update
rm -rf "${download_dir}"
```

이미 `sciectl`이 설치되어 있다면 아래 명령으로 최신 버전으로 업데이트할 수 있습니다.

```bash
sciectl update --tool env/sciectl
```

### 2. 로컬 저장소(`shellscripts`) Clone 환경에서의 설치 (개발용)
저장소가 로컬에 `clone`되어 있는 경우, `utils/scriptctl` 도구를 사용하여 직접 설치할 수 있습니다.

```bash
# 개인 환경 설치 (~/.local/bin, 사용자 자동완성 및 ~/.local/share/man 등록)
../../utils/scriptctl/scriptctl install --script ./sciectl --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 및 /usr/local/share/man 등록)
../../utils/scriptctl/scriptctl install --script ./sciectl --target global
```
