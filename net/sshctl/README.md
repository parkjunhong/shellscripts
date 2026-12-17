# 🔑 sshctl

OpenSSH 기반의 다중 서버 접속 정보(호스트, 포트, 계정, 비밀번호/키 인증, 그룹)를 암호화하여 안전하게 저장하고, 인터랙티브 `curses` TUI(기본) 및 고성능 컬러 CLI(`--no-tui` / `--list-all`)를 통해 고속 검색·일괄 관리·즉시 SSH 접속을 수행하는 **Pure Python 3 (표준 라이브러리 전용, Python 3.8+)** CLI/TUI 도구입니다.

---

## ✨ 주요 특징

1. **Pure Python 3 고속 엔진 및 무의존 실행 (Stdlib-only)**
   * 외부 `jq`, `md5sum`, `sha256sum`, `openssl`, `column` 서브프로세스 없이 Python 3.8+ 표준 라이브러리만으로 동작합니다.
   * **내장 T-Table AES-256-CBC 엔진**과 세션 단위 파생키·복호화 캐시, 검색식 선행 필터링 및 지연 복호화로 대규모 인벤토리(100~500대+)에서도 수십 ms 내에 응답합니다.
   * 기존 `~/.sshctl/configuration.conf` 및 `ENC::<base64>` (OpenSSL `Salted__` SHA-256 / 레거시 MD5) 포맷과 **100% 하위 호환**됩니다.
2. **강력한 보안 설계**
   * 사용자 계정명(`username`) 및 비밀번호/키 경로(`credential`)를 OpenSSH 개인키(`masterkey.pem`) 파생 대칭키(AES-256-CBC)로 암호화 저장합니다.
   * 프로세스 내부 암복호화 및 `sshpass -d <fd>` 파이프 전달로 명령행 인자(`/proc/<pid>/cmdline`) 비밀 노출을 차단합니다.
   * 화면 출력 시 credential은 기본적으로 `****************` 마스킹되며, 접속·삭제·그룹이동 모드에서는 항상 마스킹이 강제됩니다.
3. **인터랙티브 TUI (기본) & 고성능 컬러 CLI (`--no-tui` / `--list-all`)**
   * **인터랙티브 TUI (대화형 선택 모드 기본)**: 그룹별 컬러 구분선·컬럼별 컬러링, `Name`/`Host` 무절삭 우선 배분, 실시간 터미널 창 크기 변경 대응(`resizeterm` + 전체 재그리기), 방향키(`↑/↓`), 가로 스크롤(`←/→`), 숫자 즉시 점프(`0-9`), 실시간 증분 검색(`/`), 그룹 순환 필터(`Tab`), 체크박스 다중 선택(`Space`/`a`)을 제공합니다. 선택 확정 시 깔끔한 접속 요약 카드를 남긴 뒤 SSH 세션에 진입합니다.
   * **고성능 컬러 CLI (`--no-tui`, `--list-all`, 파이프 자동 폴백)**: Unicode 라운드 박스 테이블, 그룹별 색상 및 경계 구분선, `KEY`/`PWD` 인증 배지, 비표준 포트(`!= 22`) 강조, 다중 선택 시 콤마·범위·전체(`1,3-5`, `all`) 입력을 지원하며, 파이프/리다이렉션 또는 `--no-color` 지정 시 평문 테이블로 자동 전환됩니다.
4. **풍부한 검색 표현식(Search Expression) 지원**
   * `{키워드}`, `%포함%`, `접두사%`, `%접미사`, `and`, `or`, 중첩 중괄호 및 암묵적 `and` 조합으로 `group`/`name`/`host`를 정밀 필터링합니다.
5. **지능형 Bash 자동 완성 (`sshctl.completion`)**
   * Long Option 상호 배타 필터링, `--number` 범위 제안 및 저장된 연결 이름(`connections[].name`) 자동 완성을 `python3` 기반으로 제공합니다.
6. **보조 유틸리티 제공 (`update-after-git-pull.sh`)**
   * 저장소 최신화(`git pull`) 이후 설정 파일 복사 및 환경 동기화를 지원하는 보조 스크립트가 함께 제공됩니다.

---

## ⚙️ 파라미터 명세 (Long Option 전용)

### 1. 기본 실행 형태
```bash
sshctl [Global Options] [커맨드/표현식]
```

### 2. 전역 옵션 (Global Options)
| 옵션 | 기본값 | 설명 |
| :--- | :---: | :--- |
| `--config <file>` | `~/.sshctl/configuration.conf` | sshctl 설정 파일 경로 (`SSH_CMD_CONFIG` 환경변수 지원) |
| `--masterkey <file>` | `~/.sshctl/masterkey.pem` | 민감정보 암/복호화에 사용할 OpenSSH 개인키 경로 (`SSH_CMD_MASTERKEY` 지원) |
| `--show-credential` | 비활성 (마스킹) | `--list-all`, `--add-connection`, `--modify-connection`에서 credential 평문 출력 |
| `--number <N>` | - | 필터링된 결과 중 N번째 항목으로 즉시 바로 접속 (connect 모드 전용) |
| `--no-tui` | 비활성 (TUI 기본) | 인터랙티브 `curses` TUI를 끄고 컬러 CLI 테이블 + 번호 프롬프트로 실행 |
| `--tui` | 대화형 모드 기본 | 인터랙티브 `curses` TUI 명시적 활성화 (`--list-all --tui` 시 읽기 전용 탐색) |
| `--no-color` | 비활성 | ANSI 컬러 및 Unicode 박스 비활성화 (`NO_COLOR` 환경변수 자동 감지) |
| `--help` | - | 도움말 메시지 출력 및 종료 |

### 3. 주요 커맨드 (Commands, 상호 배타적)
| 커맨드 | 설명 |
| :--- | :--- |
| *(생략)* | 전체 connection 목록 출력 후 번호 선택 대화형 접속 |
| `<expr>` | 검색식 `<expr>`로 필터링된 목록 출력 후 대화형 접속 |
| `--list-all [expr]` | SSH connection 목록 조회 (접속하지 않음) |
| `--add-connection` | 새로운 SSH connection 8단계 대화형 신규 등록 |
| `--modify-connection [expr]` | 대상 connection 선택 후 속성 수정 |
| `--delete-connection [expr]` | 대상 connection 다중 선택(`1,3-5`, `all` 또는 TUI `Space`) 및 확인 후 삭제 |
| `--move-group [expr]` | 대상 connection의 소속 그룹(Group) 변경 |
| `--modify-credential [expr]` | 여러 password 인증 connection의 비밀번호 일괄 변경 |
| `--version` | `sshctl` 버전 출력 |

### 4. `--tui` 단축키 안내
> 💡 한글 2벌식 자모(`ㅁ`→`a`, `ㅡ`→`m`, `ㅇ`→`d`, `ㅂ`→`q`, `ㅛ`→`y`, `ㅜ`→`n`, `ㅓ`/`ㅏ`/`ㅗ`/`ㅣ`→`j`/`k`/`h`/`l` 등), 전각 문자 및 주요 비영어 자판 상태에서도 한/영 전환 없이 단축키와 확인 모달이 동일하게 동작합니다. (`/` 실시간 검색 및 폼 입력에서는 원문 유지)

| 키 | 동작 |
| :---: | :--- |
| `↑` / `↓` (`j` / `k`), `PgUp` / `PgDn`, `g` / `G` | 항목 이동 및 페이지 스크롤 |
| `←` / `→` (`h` / `l`) | 초협소 터미널에서 전체 폭 행 가로 스크롤 (`Name`/`Host` 무절삭 유지) |
| `A` / `a` | 기본 TUI 모드에서 신규 연결 정보 추가 (8단계 폼 후 자동 복귀) |
| `M` / `m` | 기본 TUI 모드에서 현재 선택된 연결 정보 수정 (8단계 폼 후 자동 복귀) |
| `D` / `d` | 기본 TUI 모드에서 현재 선택된 연결 정보 삭제 (확인 모달 후 즉시 반영) |
| `0`–`9` | 번호(`#`) 즉시 점프 |
| `/` | 실시간 검색 표현식 필터 입력 (`Enter` 확정, `Esc` 초기화) |
| `Tab` | 그룹별 순환 필터 (`ALL` → `default` → ...) |
| `Space` / `a` | 다중 선택 모드(`--delete-connection`, `--modify-credential`) 체크박스 토글 / 전체 선택 |
| `s` | credential 평문/마스킹 토글 (`--list-all`, `--modify-connection` 한정) |
| `Enter` | 선택 확정 |
| `Ctrl+L` | 화면 전체 수동 새로고침 |
| `q` / `Esc` | 취소 및 종료 |

---

## 🚀 사용 예시

```bash
# 1) 인터랙티브 TUI(기본)로 실시간 검색/그룹 필터링 후 접속
sshctl

# 2) TUI 없이 컬러 CLI 테이블 조회 및 번호 선택 접속
sshctl --no-tui

# 3) 'prod' 그룹 중 1번째 서버로 목록 출력 없이 즉시 접속
sshctl "{prod}" --number 1

# 4) 복합 검색식으로 목록 조회 (개발망 또는 스테이징의 nginx 서버)
sshctl --list-all "{dev} or {stage} and %nginx%"

# 5) 신규 SSH 연결 정보 대화형 등록
sshctl --add-connection

# 6) 특정 서버 정보 수정 (평문 확인 포함)
sshctl --modify-connection "api-server" --show-credential

# 7) TUI 체크박스로 다수 서버 비밀번호 일괄 변경
sshctl --modify-credential

# 8) 파이프 연동 (ANSI 제어문자 자동 제거)
sshctl --list-all | grep prod
```

---

## 🧩 보조 도구 (`update-after-git-pull.sh`)

`net/sshctl/update-after-git-pull.sh`는 git 저장소에서 최신 변경사항을 당겨온(`git pull`) 뒤, 개인 설정 파일 동기화 작업을 자동화하는 보조 스크립트입니다:

```bash
./update-after-git-pull.sh --git-dir <git경로> --src-dir <원본경로> --tgt-dir <대상경로>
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

### 2. 도구 설치

`sciectl` 도구를 사용하여 개인 실행 경로(`~/.local/bin`) 또는 시스템 전역 경로에 간편하게 설치할 수 있습니다. 설치 시 Bash 자동완성 스크립트와 `man` 매뉴얼 페이지도 시스템 표준 경로에 자동으로 등록됩니다.

```bash
# 개인 환경 설치 (~/.local/bin, 사용자 자동완성 등록)
sciectl install --tool net/sshctl --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool net/sshctl --target global
```
