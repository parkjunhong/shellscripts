# 🐳 dockmon

터미널 분할 환경(Terminator, tmux 등)에서 상시 실행해 두고 **Rootful 및 Rootless Docker** 환경의 컨테이너, 이미지, 브릿지 네트워크 상태와 실시간 `RX / TX` 트래픽을 직관적으로 모니터링할 수 있는 Python 3 표준 라이브러리 전용 경량 TUI 도구입니다.

---

## ✨ 주요 특징

1. **Rootful 및 Rootless Docker 환경 자동 감지**
   * `docker info`의 `SecurityOptions` 및 `DOCKER_HOST`를 검사하여 실행 모드를 자동 판별합니다.
   * Rootful 환경에서는 호스트 `/proc/net/dev`를 직접 읽고, Rootless 환경에서는 `dockerd-rootless/child_pid` 및 `dockerd` PID를 탐색해 `/proc/<pid>/net/dev` 직접 읽기(`nsenter` 폴백)로 네트워크 네임스페이스 통계를 실시간 수집합니다.
2. **Zero-Dependency 순수 Python 3 표준 라이브러리 구현**
   * 외부 `pip` 패키지 없이 Python 3.8+ 내장 라이브러리(`curses`, `subprocess`, `threading`, `json` 등)만으로 폐쇄망 및 최소 설치 서버에서 즉시 실행됩니다.
3. **3-패널 실시간 TUI 대시보드 및 비동기 데이터 수집**
   * 상단 `[1] CONTAINERS` / `[2] IMAGES` 탭 전환, 하단 좌측 `[3] BRIDGE NETWORKS`(인터페이스·IPv4·실시간 `↓RX ↑TX`, `B/KB/MB/GB/TB/PB` 자동 변환), 하단 우측 선택 브릿지 상세 및 연결 컨테이너 목록을 한 화면에 제공합니다.
   * 백그라운드 수집 스레드와 `curses` 렌더링 루프를 분리하여 UI 입력 블로킹을 원천 차단하며, Docker 데몬 중지·재시작 시에도 크래시 없이 오류 상태를 표시하고 자동 재연결합니다.
4. **긴 텍스트 잘림(Truncation) 방지 및 고정/가변 컬럼 폭 최적화 (`[1]`, `[2]`, `[3]` 공통)**
   * 고정형 컬럼(`CONTAINER ID`, `LAUNCH`, `IMAGE ID`, `EXTRA`, `DRIVER`, `SCOPE` 등)에 상한 폭(`max_width`)을 적용하고, 여분 폭을 가변 핵심 컬럼(`IMAGE`, `PORTS`, `NAMES`, `MOUNTS`, `REPOSITORY` 등)에 집중 배분하는 Water-filling 분배 엔진
   * `[1] CONTAINERS`의 `IMAGE` 목록에서 `@sha256:...` 다이제스트 꼬리를 제외하여 가독성 향상 (Inspect 모달에서는 원본 전체 유지)
   * 가로 스크롤(`[ / ]` 또는 `h / l`) 및 `Enter` 키로 선택 항목의 전체 필드를 확인하는 상세 Inspect 모달
5. **`htop` 스타일 컬럼 설정 모달(마우스 좌·우클릭) 및 다중 인스턴스 실시간 동기화**
   * `F2` 또는 `c` 키로 `[1]`, `[2]`, `[3]` 테이블의 컬럼 표시 여부와 출력 순서를 편집(마우스 좌클릭 선택, 우클릭 좌측 해제/우측 설정)하고 `~/.config/dockmon/config.json`에 영속 저장합니다.
   * 동일 서버에서 여러 `dockmon`을 동시 실행할 때 `containers.json`과 `config.json` 변경 사항을 파일 락(`fcntl.flock`)과 함께 실시간 동기화합니다.
6. **실시간 리소스 제어, `down` 상태 영속 관리, 인-TUI `sudo` 모달 및 우측 내부 터미널 창(`[5] TERMINAL`)**
   * **`[1] CONTAINERS` 제어 및 자동 재연결 로그**: `docker compose` / `systemd`(래퍼 스크립트·drop-in·`systemctl` 활성 상태 실시간 반영) / `docker` 실행 방식을 자동 감지하여, 기존 `systemd` 서비스가 중지된 상태에서 수동으로 `docker compose up -d` 등으로 구동된 경우에도 실행 방식을 즉시 현행화하고 `down` 상태를 `~/.config/dockmon/containers.json`에 영속 관리합니다. `systemd` 관리자 권한은 터미널을 이탈하지 않고 TUI 내부 마스킹 비밀번호 모달로 인증하며, `[L/l]` ANSI 컬러 실시간 로그는 컨테이너 종료 시 `[WAITING]` 대기 후 재시작/재생성 감지 즉시 자동 재연결됩니다.
   * **`[2] IMAGES` 트리 시각화 및 관리**: 동일 Repository에 2개 이상 태그가 존재하는 이미지를 계층형 트리로 시각화(`t` 토글, `Space` 접기/펼치기, `Enter` 그룹 Inspect)하며, Tree/Flat 모드 모두 기본 `REPOSITORY`→`TAG` 알파벳 오름차순으로 일관 정렬됩니다. `[P/p]` 이미지 Pull(PTY 기반 실시간 레이어 진행률 바 표시)과 `[D/d]` 미사용 이미지(`EXTRA!=U`) 삭제를 지원합니다.
   * **`[3] BRIDGE NETWORKS` CRUD**: `[N/n] New`, `[E/e] Edit`, `[D/d] Delete` 명령으로 브릿지 네트워크를 관리하며, IPv4/CIDR/Gateway 유효성·기존 Docker 네트워크 및 시스템 라우팅 대역 중첩(Overlap)을 사전 검증합니다.
   * **우측 내부 터미널 창(`[5] TERMINAL`)**: 외부 패키지 의존성 없는 순수 Python 3 표준 라이브러리 PTY/VT100 기반으로 `F4` 키를 눌러 우측 분할 영역에서 대화형 쉘(`$SHELL`)을 바로 실행할 수 있습니다. `F6`(상/하 가로분할)·`F7`(좌/우 세로분할) 또는 타이틀 `[─][│]` 클릭으로 Terminator 스타일 재귀 분할을 지원하며, 타이틀바 드래그로 5영역 도킹(중앙 Swap / 상·하·좌·우 재분할), 경계선 드래그 리사이즈, `exit` 입력 시 즉시 닫기, 패인 축소 시 Keep-Alive Auto-Hide를 지원합니다.

---

## ⚙️ 파라미터 명세

모든 옵션은 **Long Option 전용**으로 동작합니다 (`-h` 등 단축 옵션 미지원).

| 옵션 | 인자 형식 | 기본값 | 설명 |
| :--- | :--- | :---: | :--- |
| `--interval` | `<초>` | `1.0` | 화면 및 데이터 갱신 주기 지정 (허용 범위: `0.5` ~ `60.0`) |
| `--mouse-scroll-lines` | `<줄수>` | `3` | 마우스 휠 1틱당 상/하 스크롤 이동 줄 수 지정 (허용 범위: `1` ~ `20`) |
| `--config` | `<경로>` | `~/.config/dockmon/config.json` | 사용자 지정 설정 파일(`config.json`) 경로 지정 |
| `--running-only` | 없음 | `false` | 실행 중인 컨테이너만 표시 (기본: 중지 포함 전체 표시) |
| `--no-dangling-images` | 없음 | `false` | `<none>` 중간 레이어 이미지 제외 (기본: 전체 이미지 표시) |
| `--once` | 없음 | `false` | TUI를 열지 않고 현재 스냅샷을 1회 출력 후 종료 |
| `--format` | `<table\|json>` | `table` | `--once` 모드 실행 시 출력 형식 지정 |
| `--verbose` | 없음 | `false` | 진단용 디버그 로그를 표준 에러(`stderr`)로 출력 |
| `--version` | 없음 | - | 버전 정보 출력 후 종료 |
| `--help` | 없음 | - | 도움말 메시지 출력 후 종료 |

### TUI 주요 단축키

| 단축키 | 동작 |
| :--- | :--- |
| `Tab` / `Shift+Tab` | 패널 포커스 정방향 / 역방향 전환 (`상단 테이블` ↔ `[3]` 브릿지 목록 ↔ `[4]` 브릿지 상세 ↔ `[5]` 내부 터미널) |
| `1` / `2` / `3` / `4` / `5` | `[1] CONTAINERS` / `[2] IMAGES` / `[3] BRIDGE NETWORKS` / `[4] NETWORK DETAIL` / `[5] TERMINAL` 즉시 이동 |
| `마우스 좌클릭` | 패널·탭·행 선택, 컬럼 헤더 클릭 정렬 토글(`▲/▼`), 컬럼 설정 모달(`F2`/`c`) 좌/우 선택, 최상단 버전 타이틀 클릭 시 `README.md` / 우측 `Issues` 클릭 시 작성 안내 팝업(전 환경 통합, GUI에서는 팝업 내 `[o]`로 브라우저 열기) |
| `마우스 휠 상/하` | 커서 위치 패널(`[1]`~`[5]`) 및 모달 상/하 스크롤 (기본 3줄, `F3`/`o` 전체 설정에서 변경 가능, 포커스 이동 없음) |
| `마우스 우클릭` | `[1]`~`[5]` 컨텍스트 메뉴(제어 및 세부 텍스트 복사 — 이름·ID·이미지·Subnet/GW·연결 컨테이너 IP·터미널 화면/스크롤백) 열기, 컬럼 설정 모달(`F2`/`c`) 좌측 해제·우측 설정 (터미널 기본 메뉴: `Shift+우클릭`) |
| `↑` / `↓` / `PgUp` / `PgDn` | 행 선택 및 상세 패널 스크롤 |
| `←` / `→` | `[1]`, `[2]` 포커스 시 Panel `[1]` ↔ `[2]` 전환 / `[3]` 포커스 시 브릿지 목록 넓이 조절 |
| `Shift+↑` / `Shift+↓` | `[1]`~`[4]` 상/하 패널 높이 조절 (`config.json` 자동 저장) |
| `Shift+←` / `Shift+→` | `[3]`, `[4]` 하단 브릿지/상세 패널 넓이 조절 |
| `Ctrl+←` / `Ctrl+→` | `[1]`~`[4]` 전체 좌/우 분할에서 왼쪽 대시보드 공간 넓이 조절 |
| `마우스 드래그` | 패널·터미널 경계선 단독 좌클릭 드래그 리사이즈, 내부 터미널 타이틀 드래그 5영역 도킹(중앙 Swap / 상·하·좌·우 재분할), **`Ctrl + 좌클릭 드래그`** 시 `[1]`~`[5]` 전 패널 내부 경계 한정 텍스트 선택 후 미니 컨텍스트 메뉴(`Copy` / `Paste to [5]` / `Cancel`, `F3/o`에서 즉시 복사 전환 가능) |
| `w` | 리사이즈 모드 토글 (일반 방향키 `↑/↓/←/→`로 높이·넓이·터미널 비율 조절, `Esc`/`w` 종료) |
| `[` / `]` 또는 `h` / `l` | 현재 포커스 테이블(`[1]`, `[2]`, `[3]`) 가로 스크롤 |
| `Enter` | 선택된 컨테이너·이미지(그룹 헤더 포함)·브릿지 네트워크 전체 필드 Inspect 팝업 열기 |
| `y` / `Y` (한글 `ㅛ`) | 현재 포커스 패널(`[1]`~`[4]`) 선택 항목 또는 팝업(`Inspect`/`Issues`/`Logs`) 텍스트 복사 (로컬 CLI·내장 `GTK3`/`tkinter` 및 원격 SSH `RemoteForward` 브릿지(`--clipboard-bridge`)로 즉시 복사; 브릿지 미설정 원격 접속 시에도 시작 시 `DA2` 터미널 자동 판별로 `Konsole`·`Tabby`·`VTE 0.78+` 등은 **팝업 없이 `[OSC52]` 즉시 복사**, Ubuntu 24.04 `VTE 0.76`에서만 안전 폴백 `COPY VIEW` 표시 — `F3/o`에서 `auto`/`off`/`on` 전환 가능) |
| `F9` | 현재 포커스 패널(`[1]`~`[5]`)만의 순수 텍스트를 전체폭 세로 컴팩트 `COPY VIEW` 드로어(열 0 정렬·`clrtoeol`)로 열어 공백·테두리 오염 없이 자유 드래그 복사 (`F9`/`Esc`/`Enter`/`q` 복귀) |
| `F2` 또는 `c` | `htop` 스타일 컬럼 표시/순서 설정 모달 열기 (`[1]`, `[2]`, `[3]` 공통, 마우스 좌/우클릭 지원) |
| `F3` 또는 `o` | 프로그램 전체 설정 모달 열기 (마우스 휠 줄 수·갱신 주기·필터·분할 비율·내부 터미널 임계값 편집 및 `config.json` 저장) |
| `F4` / `Ctrl+]` | 우측 내부 터미널 창(`[5] TERMINAL`) 열기·숨김 토글(`exit` 시 즉시 닫기) / 터미널 포커스 중 대시보드 복귀 |
| `F6` / `F7` (`[─]`/`[│]`) | 내부 터미널 상/하 가로분할(`F6`) 및 좌/우 세로분할(`F7`) |
| `Shift+Alt+↑↓←→` / `F8` | 다중 분할된 내부 터미널 창 간 최우선 방향 포커스 이동(`Shift+Alt+방향키`, 보조 `Ctrl+Alt`/`Alt+방향키`) 및 순환 이동(`F8`) |
| `[1] S/s`, `R/r`, `D/d`, `X/x`, `L/l` | 선택된 컨테이너 Start(`down` 재기동 포함) / Restart(재시작) / Down / Stop(인-TUI `sudo` 모달) / ANSI 컬러 실시간 로그(재시작 자동 재연결) |
| `[2] P/p`, `D/d`, `t`, `Space` | 이미지 Pull(PTY 기반 실시간 레이어 진행률 바·마우스 클릭·커서 이동·중간 편집·`docker pull` 자동 제거·중복/OCI 태그 경고·실패 더미 정리) / 미사용 이미지(`EXTRA!=U`) 삭제 / 트리·플랫 뷰 전환 / 그룹 접기·펼치기 |
| `[3] N/n`, `E/e`, `D/d` | 브릿지 네트워크 Create / Modify(확인 팝업) / Delete(삭제 확인 + 연결 컨테이너 존재 시 2단계 재확인 후 분리·삭제) 및 IPv4·Subnet 중첩 검증 |
| `+` / `-` | 실시간 갱신 주기 증가 / 감소 |
| `Space` (또는 `[1/3/4]` `p`) | 백그라운드 갱신 일시정지 / 재개 (`[2]` 그룹 헤더에서는 `Space`가 접기/펼치기) |
| `F5` (또는 `[2]`~`[4]` `r`) | 즉시 수동 새로고침 |
| `q` | 종료 확인 팝업 열기 (`y`/`Enter` 종료, `n`/`Esc` 취소) |

---

## 🚀 사용 예시

```bash
# 1) 기본 실시간 TUI 대시보드 실행 (갱신 주기 1.0초)
dockmon

# 2) 2초 주기로 실행 중인 컨테이너만 모니터링
dockmon --interval 2.0 --running-only

# 3) 사용자 지정 설정 파일로 실행
dockmon --config ~/my-dockmon.json

# 4) 비대화형 1회 스냅샷 출력 (테이블 / JSON)
dockmon --once
dockmon --once --format json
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

`sciectl` 도구를 사용하여 개인 실행 경로(`~/.local/bin`) 또는 시스템 전역 경로에 간편하게 설치할 수 있습니다. 설치 시 Bash 자동완성 스크립트(`.completion`)와 `man` 매뉴얼 페이지(`man1`, `man5`)도 시스템 표준 경로에 자동으로 등록됩니다.

```bash
# 개인 환경 설치 (~/.local/bin, 사용자 자동완성 및 man 페이지 등록)
sciectl install --tool docker/dockmon --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 및 man 페이지 등록)
sciectl install --tool docker/dockmon --target global
```

### 3. 복사 기능 지원 적용

> [!IMPORTANT]
> **반드시 `dockmon`이 설치된 원격 서버/장비가 아니라, 해당 서버에 SSH로 접속하는 '로컬 호스트(내 PC/워크스테이션) 환경'에서 실행해야 합니다.**

호스트 PC에 위 `2. 도구 설치`로 `dockmon`을 직접 설치한 경우에는 [`dockmon.post-install`](dockmon.post-install)이 자동 실행되어 SSH 원격 복사 브릿지가 함께 구성됩니다.

그러나 **원격 작업 서버에만 `dockmon`을 설치하고, 접속하는 로컬 호스트 PC에는 `dockmon`을 설치하지 않은 경우**에는 아래 스크립트를 **로컬 호스트 PC**에서 1회 실행해 Write-Only SSH 클립보드 브릿지(`127.0.0.1:24891`)와 `~/.ssh/config`의 `RemoteForward` 설정만 단독으로 적용할 수 있습니다.

```bash
download_dir="/tmp/dockmon-clipboard-init"
mkdir -p "${download_dir}"

# 1) dockmon.post-install 다운로드 및 실행 권한 부여
curl -sfLo "${download_dir}/dockmon.post-install" https://raw.githubusercontent.com/parkjunhong/shellscripts/refs/heads/main/docker/dockmon/dockmon.post-install
chmod +x "${download_dir}/dockmon.post-install"

# 2) 로컬 호스트(접속 클라이언트 PC) 환경에 원격 복사 브릿지 적용 후 임시 파일 정리
"${download_dir}/dockmon.post-install"
rm -rf "${download_dir}"
```

* 적용 완료 후 **새 SSH 세션**으로 작업 서버에 접속하면, 기본 `console` · `Konsole` · `Terminator` · `Tabby` 등 호스트 터미널 종류와 무관하게 `dockmon`에서 `[Y/y]` / 우클릭 복사 / `Ctrl + 좌클릭 드래그` 시 복사 팝업 없이 로컬 호스트 클립보드로 즉시 복사됩니다.
* 원격 SSH 세션이나 GUI가 없는 헤드리스 서버에서 실수로 실행하더라도 자동으로 감지하여 아무 설정도 변경하지 않고 안전하게 종료됩니다.

---

## 🐛 이슈 리포트 및 개선 요청

버그 제보 및 기능 개선 요청은 [GitHub Issues](https://github.com/parkjunhong/shellscripts/issues) (또는 TUI 최상단 헤더 우측 `Issues` 클릭 — 데스크톱 GUI 및 SSH 모든 환경에서 `Issues URL`·`이슈/버그 작성 안내`(현재 환경 요약 포함)·`안내` 팝업 통합 표시, GUI 환경에서는 팝업 내 `[o]` 키로 브라우저 열기 지원)로 등록해 주세요.

> **한글/비영문 키보드 단축키 지원**: 한글 2벌식 자모(`ㅂ`=`q`, `ㄱ`=`r`, `ㄴ`=`s`, `ㅇ`=`d`, `ㅌ`=`x`, `ㅣ`=`l`, `ㅐ`=`o`, `ㅊ`=`c` 등) 및 전각 영숫자 입력 상태에서도 대시보드·모달 단축키가 자동으로 동작하며, `[5] TERMINAL` 내부 쉘에서는 한글 UTF-8 입력이 원본 그대로 전달됩니다.
