# 🌐 Net (Network & Security Management Scripts)

시스템 네트워크 설정, 방화벽(firewalld), SSH 터널링 및 다중 호스트 관리, 소켓 연결 모니터링을 지원하는 통합 네트워크 유틸리티 스크립트 모음입니다.

---

## 🛠️ 제공 도구 목록

모든 도구는 표준 **Canonical Directory** 구조로 배치되어 있으며, 각 디렉토리 내에 독립 실행 스크립트, Bash 자동 완성(`.completion`), 상세 `README.md`를 포함합니다.

| 도구명 | Canonical 경로 | 주요 기능 및 특징 | Bash 자동완성 | 개별 문서 |
| :--- | :--- | :--- | :---: | :---: |
| **ssh-clip-bridge** | [`ssh-clip-bridge/`](ssh-clip-bridge/ssh-clip-bridge.release) | OSC 52에 의존하지 않고 SSH RemoteForward(`127.0.0.1:24891`)로 CLIPBOARD와 PRIMARY를 동시 동기화하는 Go 기반 Write-Only SSH 클립보드 브릿지 데몬 (외부 저장소 릴리스 연동) | ✅ 지원 | [외부 저장소](https://github.com/parkjunhong/ssh-clip-bridge#readme) |
| **ssh-proxy** | [`ssh-proxy/`](ssh-proxy/ssh-proxy) | 바스천(Jump) 프록시 경유 SSH 접속 및 목적지 서비스 별칭 관리 | ✅ 지원 | [상세보기](ssh-proxy/README.md) |
| **sshctl** | [`sshctl/`](sshctl/sshctl) | OpenSSH 접속 자격증명 암호화 관리, 표현식 검색 및 대화형 연결 | ✅ 지원 | [상세보기](sshctl/README.md) |
| **add-vlan-routes** | [`add-vlan-routes/`](add-vlan-routes/add-vlan-routes) | Linux 및 macOS 환경에서 물리 인터페이스 자동 감지 기반 영구 VLAN 정적 라우팅 제어 | ✅ 지원 | [상세보기](add-vlan-routes/README.md) |
| **ps-port** | [`ps-port/`](ps-port/ps-port) | 프로세스 커맨드라인 패턴 매칭 기반 리슨 및 활성 네트워크 포트 추적 (JSON 지원) | ✅ 지원 | [상세보기](ps-port/README.md) |
| **fwc-docker-policy** | [`fwc-docker-policy/`](fwc-docker-policy/fwc-docker-policy) | 외부 유입 트래픽을 Docker 컨테이너로 연결하는 firewalld Policy 자동 생성 | ✅ 지원 | [상세보기](fwc-docker-policy/README.md) |
| **fwc-cli** | [`fwc-cli/`](fwc-cli/fwc-cli) | firewalld Zone별 규칙(IP, 포트, 서비스, 리치룰 등) 조회·추가·삭제·초기화 CLI 래퍼 | ✅ 지원 | [상세보기](fwc-cli/README.md) |
| **mtr-netstat-conns** | [`mtr-netstat-conns/`](mtr-netstat-conns/mtr-netstat-conns) | netstat 연결 상태 모니터링 및 다중 파이프라인 필터링·정렬 | ✅ 지원 | [상세보기](mtr-netstat-conns/README.md) |
| **scp-dir** | [`scp-dir/`](scp-dir/scp-dir) | `sshpass` 기반 비밀번호 자동 인증을 통한 원격 디렉토리 생성 및 파일/디렉토리 복사(SCP) | ✅ 지원 | [상세보기](scp-dir/README.md) |
| **nicctl** | [`nicctl/`](nicctl/nicctl) | Python 3 표준 라이브러리 기반 통합 NIC 조회·실시간 TUI 모니터링 및 IP/DNS 백엔드(`NetworkManager`/`Netplan`/`networkd`) 제어 | ✅ 지원 | [상세보기](nicctl/README.md) |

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
sciectl install --catalog network --target local

# 2. 개별 도구 설치 (개인 환경 ~/.local/bin, 사용자 자동완성 등록)
sciectl install --tool net/add-vlan-routes --target local
sciectl install --tool net/fwc-cli --target local
sciectl install --tool net/fwc-docker-policy --target local
sciectl install --tool net/mtr-netstat-conns --target local
sciectl install --tool net/nicctl --target local
sciectl install --tool net/ps-port --target local
sciectl install --tool net/scp-dir --target local
sciectl install --tool net/ssh-clip-bridge --target local
sciectl install --tool net/ssh-proxy --target local
sciectl install --tool net/sshctl --target local

# 3. 개별 도구 설치 (시스템 전역 /usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool net/add-vlan-routes --target global
sciectl install --tool net/fwc-cli --target global
sciectl install --tool net/fwc-docker-policy --target global
sciectl install --tool net/mtr-netstat-conns --target global
sciectl install --tool net/nicctl --target global
sciectl install --tool net/ps-port --target global
sciectl install --tool net/scp-dir --target global
sciectl install --tool net/ssh-clip-bridge --target global
sciectl install --tool net/ssh-proxy --target global
sciectl install --tool net/sshctl --target global
```
