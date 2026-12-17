# 🌐 nicctl

RHEL/Rocky/AlmaLinux, Ubuntu, Arch Linux 등 Linux 배포판과 **macOS(Darwin)**의 네트워크 관리 백엔드(**NetworkManager**, **Netplan**, **systemd-networkd**, **ifcfg**, **macOS `networksetup`**)를 단일 인터페이스로 추상화하여 **NIC 정보 조회, 실시간 트래픽 시각화 모니터링, IP/DNS 및 링크 상태 제어**를 제공하는 Python 3 표준 라이브러리 전용 CLI/TUI 도구입니다.

---

## ✨ 주요 특징

1. **백엔드 자동 감지 및 어댑터 추상화**
   * Linux에서는 실제 활성화된 네트워크 데몬과 설정 파일을 순차 감지(`NetworkManager` → `Netplan` → `systemd-networkd` → `ifcfg`)하고, macOS에서는 `networksetup` + `ifconfig` 백엔드를 자동 연결하여 동일한 명령어로 조회·설정을 반영합니다.
2. **Zero-Dependency 순수 Python 3 표준 라이브러리 구현**
   * 외부 `pip` 패키지 없이 Python 3.8+ 내장 라이브러리(`curses`, `argparse`, `ipaddress`, `json`, `subprocess` 등)와 OS 기본 네트워크 도구(Linux `/sys/class/net`·`iproute2`, macOS `ifconfig`·`netstat`·`scutil`·`networksetup`)만 사용하여 폐쇄망 및 최소 설치 환경에서도 즉시 실행됩니다.
3. **하이브리드 UX (대화형 TUI 대시보드 + Long Option 전용 CLI)**
   * 인자 없이 `nicctl`만 실행하면 터미널 크기 변화(`SIGWINCH`)에 자동 대응하는 `curses` 기반 실시간 대시보드가 열립니다.
   * `info`, `mon`, `set`, `up`, `down` 서브커맨드와 Long Option(`--option`) 전용 인터페이스로 자동화 스크립트 연동이 용이합니다.
4. **최소 권한 원칙 및 운영 안전장치 내장**
   * 도구 프로세스 전체를 `root`로 실행하지 않고 일반 사용자 권한으로 동작하며, 실제 설정 변경 시 해당 백엔드 파일 기록·명령 실행에만 `sudo`를 통해 최소 권한을 부여합니다.
   * `Netplan`/`systemd-networkd`/`ifcfg` 파일 수정 전 `/tmp/nicctl_backup/` 자동 백업
   * `--dry-run` 미리보기 및 SSH 원격 접속 인터페이스 보호(`SIGHUP` 차단 및 비활성화 경고)

---

## ⚙️ 파라미터 명세

모든 옵션은 **Long Option 전용**으로 동작합니다 (`-h` 등 단축 옵션 미지원).

### 1. 실행 모드 및 서브커맨드

| 커맨드 | 설명 | 루트 권한 필요 여부 |
| :--- | :--- | :---: |
| `nicctl` *(인자 없음)* | `curses` 기반 대화형 TUI 대시보드 실행 | 일반 실행 (변경 기능 실행 시에만 `sudo` 요청) |
| `nicctl info` | NIC 상태, IP, MAC, 링크 속도, 게이트웨이, DNS 및 백엔드 조회 | 불필요 |
| `nicctl mon` | NIC별 실시간 RX/TX 속도, pps, 게이지 바 및 스파크라인 모니터링 | 불필요 |
| `nicctl set` | IPv4(`static`/`dhcp`), 게이트웨이, DNS 영구 저장 및 즉시 적용 | 변경 실행 시 해당 기능에만 `sudo` 요청 (`--dry-run` 제외) |
| `nicctl up` | 지정한 네트워크 인터페이스 활성화 | 변경 실행 시 해당 기능에만 `sudo` 요청 (`--dry-run` 제외) |
| `nicctl down` | 지정한 네트워크 인터페이스 비활성화 | 변경 실행 시 해당 기능에만 `sudo` 요청 (`--dry-run` 제외) |

### 2. 서브커맨드별 옵션

#### `nicctl info`
| 옵션 | 인자 형식 | 기본값 | 설명 |
| :--- | :--- | :---: | :--- |
| `--nic` | `<이름>` | - | 특정 인터페이스만 조회 (예: `--nic eth0`) |
| `--all` | 없음 | `false` | 루프백(`lo`) 및 가상 인터페이스(`docker0`, `veth` 등) 포함 출력 |
| `--format` | `<table\|json>` | `table` | 출력 형식 지정 |

#### `nicctl mon`
| 옵션 | 인자 형식 | 기본값 | 설명 |
| :--- | :--- | :---: | :--- |
| `--nic` | `<이름1,이름2>` | - | 모니터링 대상 인터페이스 필터링 (콤마로 다중 지정 가능) |
| `--interval` | `<초>` | `1.0` | 화면 갱신 주기 (초) |
| `--unit` | `<auto\|bps\|mbps\|pps>` | `auto` | 트래픽 표기 단위 고정 |
| `--all` | 없음 | `false` | 가상 인터페이스 포함 모니터링 |

#### `nicctl set`
| 옵션 | 인자 형식 | 필수 여부 | 설명 |
| :--- | :--- | :---: | :--- |
| `--nic` | `<이름>` | 필수 | 대상 네트워크 인터페이스 이름 |
| `--mode` | `<static\|dhcp>` | 필수 | IPv4 할당 방식 |
| `--ip` | `<IP/Prefix>` | 조건부 | 고정 IPv4 및 서브넷 프리픽스 (`--mode static` 시 필수, 예: `192.168.10.50/24`) |
| `--gateway` | `<IP>` | 선택 | 기본 게이트웨이 주소 |
| `--dns` | `<IP1,IP2>` | 선택 | 콤마(`,`)로 구분된 DNS 서버 목록 |
| `--dry-run` | 없음 | 선택 | 실제 변경 없이 실행될 백엔드 명령어 및 설정 내용 미리보기 |

#### `nicctl up` / `nicctl down`
| 옵션 | 인자 형식 | 필수 여부 | 설명 |
| :--- | :--- | :---: | :--- |
| `--nic` | `<이름>` | 필수 | 제어할 네트워크 인터페이스 이름 |
| `--persist` | 없음 | 선택 | 재부팅 후에도 상태가 유지되도록 영구 설정 프로필에 반영 |
| `--dry-run` | 없음 | 선택 | 실제 변경 없이 실행될 명령어 미리보기 |

---

## 🚀 사용 예시

```bash
# 1) 대화형 TUI 대시보드 실행
nicctl

# 2) 모든 NIC(가상 포함) 정보 JSON 출력
nicctl info --all --format json

# 3) 특정 NIC 실시간 모니터링 (Mbps 단위, 1초 주기)
nicctl mon --nic eth0,eth1 --interval 1.0 --unit mbps

# 4) 고정 IP/Gateway/DNS 설정 미리보기 (--dry-run)
nicctl set --nic eth0 --mode static --ip 192.168.10.50/24 --gateway 192.168.10.1 --dns 8.8.8.8,1.1.1.1 --dry-run

# 5) DHCP 전환 적용 (필요한 설정 변경 기능에만 sudo 권한 자동 요청)
nicctl set --nic eth0 --mode dhcp

# 6) 인터페이스 영구 활성화
nicctl up --nic eth0 --persist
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

`sciectl` 도구를 사용하여 개인 실행 경로(`~/.local/bin`) 또는 시스템 전역 경로에 간편하게 설치할 수 있습니다. 설치 시 Bash 자동완성 스크립트(`.completion`)와 `man` 매뉴얼 페이지도 시스템 표준 경로에 자동으로 등록됩니다.

```bash
# 개인 환경 설치 (~/.local/bin, 사용자 자동완성 등록)
sciectl install --tool net/nicctl --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool net/nicctl --target global
```
