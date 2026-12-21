# 🔑 sshctl

OpenSSH 기반의 다중 서버 접속 정보(호스트, 포트, 계정, 비밀번호/키 인증, 그룹)를 암호화하여 안전하게 저장하고, `ncurses`에 의존하지 않는 **Direct ANSI 셀 그리드 Pure TUI** 내부에서 연결 추가·수정·삭제·환경설정·실시간 검색 및 확인 기반 SSH 접속까지 일원화해 수행하는 **Pure Python 3 (표준 라이브러리 전용, Python 3.8+)** TUI 도구입니다.

---

## ✨ 주요 특징

1. **Pure Python 3 고속 엔진 및 무의존 실행 (Stdlib-only)**
   * 외부 `jq`, `md5sum`, `sha256sum`, `openssl`, `column` 서브프로세스 없이 Python 3.8+ 표준 라이브러리만으로 동작합니다.
   * **내장 T-Table AES-256-CBC 엔진**과 세션 단위 파생키·복호화 캐시, 검색식 선행 필터링 및 지연 복호화로 대규모 인벤토리(100~500대+)에서도 수십 ms 내에 응답합니다.
   * 기존 `~/.sshctl/configuration.conf` 및 `ENC::<base64>` (OpenSSL `Salted__` SHA-256 / 레거시 MD5) 포맷과 **100% 하위 호환**됩니다.
2. **Pure TUI 일원화 아키텍처**
   * **인라인 모달 CRUD**: 별도 CLI 전환 없이 TUI 내부 대화창 모달에서 신규 추가(`A/a`), 수정(`E/e`), 삭제(`D/d`)를 즉시 완료하고 목록에 반영합니다. 모든 입력칸에서 키보드 `←`/`→`, `Home`/`End`(`Ctrl+A`/`E`), `Delete`, 마우스 클릭 커서 이동을 지원합니다.
   * **통합 설정 모달 (`F2`) & 파일 탐색기 (`F4`/`Ctrl+O`)**: 설정 파일(`configuration.conf`)과 RSA/Masterkey 경로를 대화형 파일 탐색기로 선택·실시간 MD5 검증하고, 비밀번호/키 표시 여부를 `~/.sshctl/settings.json`(`0600`)에 저장합니다.
   * **상단/하단 상태바 고도화**: 상단 우측 실시간 시계(`YYYY-MM-DD HH:MM:SS`) 및 클릭 가능한 `Issues` 배지(`F1`/`?`로도 호출), 하단 우측 Powerline 스타일 제작자 배지(`✦ parkjunhong77@gmail.com`)를 제공합니다.
   * **안전한 조작 경험**: 오종료 방지를 위해 종료는 `[Q/q]`만 허용(`Esc`는 모달 닫기 및 검색·번호 버퍼 초기화 전용), `숫자 입력 + Enter`로 안전 점프, `Enter` 접속 전 확인 모달을 제공합니다.
   * **크로스플랫폼 렌더링 및 호환성**: 시스템 `ncurses`에 의존하지 않는 2차원 셀 그리드 + Synchronized Output(`\x1b[?2026h`/`l`) 렌더러로 macOS(iTerm2·Terminal.app)와 Linux(GNOME Terminal·Terminator·tmux)에서 한글·박스선·모달 정렬 깨짐과 잔상을 원천 차단합니다. 그룹별 컬러 구분선·컬럼별 컬러링, `Name`/`Host` 무절삭 우선 배분, `SIGWINCH` 실시간 창 크기 변경, SGR 마우스 클릭/휠, 한글 2벌식·전각·주요 비영어 자판 단축키 자동 대응, 종료 시 Alt-Screen 및 `termios` 완전 복구를 지원합니다.
3. **강력한 보안 설계**
   * 사용자 계정명(`username`) 및 비밀번호/키 경로(`credential`)를 OpenSSH 개인키(`masterkey.pem`) 파생 대칭키(AES-256-CBC)로 암호화 저장합니다.
   * 프로세스 내부 암복호화 및 `sshpass -d <fd>` 파이프 전달로 명령행 인자(`/proc/<pid>/cmdline`) 비밀 노출을 차단합니다.
   * 목록 화면에서는 기본적으로 `****************` 마스킹을 적용하며, 필요 시 `--show-credential` 또는 TUI `[F2]` 설정으로 전환할 수 있습니다.
4. **풍부한 검색 표현식(Search Expression) 지원**
   * `{키워드}`, `%포함%`, `접두사%`, `%접미사`, `and`, `or`, 중첩 중괄호 및 암묵적 `and` 조합으로 `group`/`name`/`host`를 정밀 필터링합니다.
5. **지능형 Bash 자동 완성 (`sshctl.completion`)**
   * Pure TUI 전용 Long Option 및 저장된 연결 이름(`connections[].name`) 자동 완성을 `python3` 기반으로 제공합니다.
6. **보조 유틸리티 제공 (`update-after-git-pull.sh`)**
   * 저장소 최신화(`git pull`) 이후 설정 파일 복사 및 환경 동기화를 지원하는 보조 스크립트가 함께 제공됩니다.

---

## ⚙️ 파라미터 명세 (Long Option 전용)

### 1. 기본 실행 형태
```bash
sshctl [options] [expr]
```

> ℹ️ `sshctl`은 대화형 터미널(TTY) 전용 Pure TUI 도구입니다. 모든 연결 추가·수정·삭제 및 환경 설정은 TUI 내부 단축키와 대화창 모달에서 수행합니다.

### 2. 기동 옵션 (Options)
| 옵션 | 기본값 | 설명 |
| :--- | :---: | :--- |
| `--config <file>` | `~/.sshctl/configuration.conf` | 설정 파일 경로 (`--config` > `SSH_CMD_CONFIG` > `~/.sshctl/settings.json` > 기본값) |
| `--masterkey <file>` | `~/.sshctl/masterkey.pem` | 암/복호화용 OpenSSH/RSA 개인키 경로 (`--masterkey` > `SSH_CMD_MASTERKEY` > `settings.json` > 기본값) |
| `--show-credential` | 비활성 (마스킹) | TUI 시작 시 비밀번호/키 경로 평문 표시 (TUI 내 `F2` 설정에서도 전환 가능) |
| `--version` | - | `sshctl` 버전 출력 및 종료 |
| `--help` | - | 도움말 및 TUI 단축키 안내 출력 및 종료 |

### 3. TUI 단축키 안내
> 💡 한글 2벌식 자모(`ㅁ`→`a`, `ㄷ`/`ㄸ`→`e`/`E`, `ㅇ`→`d`, `ㅂ`/`ㅃ`→`q`/`Q`, `ㅛ`→`y`, `ㅜ`→`n`, `ㅓ`/`ㅏ`/`ㅗ`/`ㅣ`→`j`/`k`/`h`/`l` 등), 전각 문자 및 주요 비영어 자판 상태에서도 한/영 전환 없이 단축키와 확인 모달이 동일하게 동작합니다. (`/` 실시간 검색 및 대화창 폼 입력에서는 원문 유지)

| 키 | 동작 |
| :---: | :--- |
| `↑` / `↓` (`k` / `j`), `PgUp` / `PgDn`, `g` / `G` | 항목 이동 및 페이지 스크롤 |
| `←` / `→` (`h` / `l`) | 초협소 터미널에서 전체 폭 행 가로 스크롤 (`Name`/`Host` 무절삭 유지) |
| `숫자 입력` + `Enter` | 해당 번호(`#`)로 커서 이동 및 입력 버퍼 자동 초기화 |
| `Enter` | 선택된 서버 SSH 접속 확인 모달 (`[y]` 접속 / `[n/Esc]` 취소) |
| `A` / `a` | TUI 내부 8항목 대화창 모달에서 신규 연결 추가 (`←/→`/`Home`/`End`/클릭 커서 이동, `F3` 비밀번호 보기, `F4`/`Ctrl+O` 키 파일 탐색기, `Ctrl+S` 저장) |
| `E` / `e` | TUI 내부 대화창 모달에서 현재 선택된 연결 수정 |
| `D` / `d` | TUI 내부 확인 모달에서 현재 선택된 연결 삭제 |
| `F2` | 설정 모달 (설정파일·RSA키 경로 탐색 및 실시간 MD5 검증, 비밀번호/키 표시 토글) |
| `F1` / `?` / 상단 `Issues` 클릭 | Issues / Bug Report 안내 모달 (이슈 URL 및 현재 실행 환경 정보) |
| `/` | 실시간 검색 표현식 필터 입력 (`Enter` 확정, `Esc` 초기화) |
| `Tab` | 그룹별 순환 필터 (`ALL` → 각 그룹) |
| `Ctrl+L` | 화면 전체 수동 새로고침 |
| `Esc` | 모달 닫기 / 검색어·번호 버퍼 초기화 (프로그램 종료 안 함) |
| `Q` / `q` | 프로그램 종료 |

---

## 🚀 사용 예시

```bash
# 1) Pure TUI 기본 실행
sshctl

# 2) 초기 검색 필터가 적용된 상태로 TUI 실행
sshctl "{dev} or {stage} and %nginx%"

# 3) 별도 설정 파일과 RSA/Masterkey를 지정하여 실행
sshctl --config ~/work/ssh.conf --masterkey ~/work/masterkey.pem

# 4) 비밀번호/키 경로 평문 표시 상태로 TUI 실행
sshctl --show-credential

# 5) 버전 및 도움말 확인
sshctl --version
sshctl --help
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
