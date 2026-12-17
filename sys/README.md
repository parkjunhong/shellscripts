# System Engineering & Administration Shell Scripts

리눅스 시스템 종합 정보 수집(`sys-info`), 패키지 버전 및 보안 패치 체인지로그 감사(`patch-info`), 디스크 사용량 초고속 분석(`disk-size`), 파일 복사/접미사 백업(`copy-suffix`), 정규식 기반 파일명 일괄 변경(`ren-files`), 명령어 소스 조회 및 지능형 편집(`cat-cli`, `vim-cli`), 그리고 서비스 라이프사이클 완전 삭제(`remove-service`)를 지원하는 표준 CLI 시스템 관리 도구 모음입니다.

모든 도구는 독립 실행형 Canonical 디렉토리 구조(`sys/<tool>/<tool>`), 최신 표준 Bash 자동완성(`.completion`), 표준 Unix 매뉴얼(`man/man1/`), 그리고 상세한 개별 `README.md`를 갖추고 있습니다.

---

## 🛠️ 제공 도구 목록

| 도구명 | Canonical 경로 | 주요 기능 및 특징 | Bash 자동완성 | 개별 문서 |
| :--- | :--- | :--- | :---: | :---: |
| **cat-cli** | [`cat-cli/`](cat-cli/cat-cli) | PATH에 등록된 명령어의 실제 실행 파일 소스를 찾아 `cat`으로 내용 출력 | ✅ 지원 | [상세보기](cat-cli/README.md) |
| **copy-suffix** | [`copy-suffix/`](copy-suffix/copy-suffix) | 날짜(`--date`), 시각(`--time`) 또는 사용자 접미사를 파일명 앞/뒤에 결합하여 스냅샷 백업 | ✅ 지원 | [상세보기](copy-suffix/README.md) |
| **disk-size** | [`disk-size/`](disk-size/disk-size) | 디렉토리 및 파일 점유 용량 고속 배치 측정, 용량별 정렬(`--sort-asc`, `--sort-desc`), 재귀 탐색 | ✅ 지원 (성능 최적화) | [상세보기](disk-size/README.md) |
| **patch-info** | [`patch-info/`](patch-info/patch-info) | 다중 OS 지원 패키지 버전 확인 및 보안 패치(CVE/USN/RHSA) 체인지로그 검색 | ✅ 지원 | [상세보기](patch-info/README.md) |
| **remove-service** | [`remove-service/`](remove-service/remove-service) | systemd/sysvinit 서비스 중지, 비활성화, 유닛 파일 삭제 및 데몬 상태 완전 초기화 | ✅ 지원 | [상세보기](remove-service/README.md) |
| **ren-files** | [`ren-files/`](ren-files/ren-files) | `sed` 확장 정규표현식(ERE) 그룹 캡처 및 후방 참조를 통한 파일명 일괄 변경 | ✅ 지원 | [상세보기](ren-files/README.md) |
| **secaudit** | [`secaudit/`](secaudit/secaudit.release) | 다중 OS 패키지·보안 권고(CVE/USN/DSA/RHSA/RLSA) 패치 감사 및 KISA/CIS 기반 서버 보안 진단 Go 기반 Hybrid CLI+TUI 도구 (외부 저장소 릴리스 연동) | ✅ 지원 | [외부 저장소](https://github.com/parkjunhong/secaudit#readme) |
| **sys-info** | [`sys-info/`](sys-info/sys-info) | 호스트, CPU, 메모리 요약 및 디스크 사용량 필터링·정렬 표 대시보드 출력 | ✅ 지원 | [상세보기](sys-info/README.md) |
| **vim-cli** | [`vim-cli/`](vim-cli/vim-cli) | 명령어 이름을 기반으로 실행 파일을 열고, 권한 부족 시 `sudo vim`으로 자동 승격 | ✅ 지원 | [상세보기](vim-cli/README.md) |

---

## 📂 디렉토리 구조

```text
sys/
├── README.md                           # Sys 도구 종합 안내 (본 문서)
├── cat-cli/
│   ├── cat-cli                        # 명령어 소스 조회 도구
│   ├── cat-cli.completion             # Bash 자동완성 스크립트
│   └── README.md                      # 개별 도구 상세 설명서
├── copy-suffix/
│   ├── copy-suffix                    # 타임스탬프 기반 파일 복사/백업 도구
│   ├── copy-suffix.completion         # Bash 자동완성 스크립트
│   └── README.md                      # 개별 도구 상세 설명서
├── disk-size/
│   ├── disk-size                      # 고성능 디스크 점유 용량 분석 도구
│   ├── disk-size.completion           # Bash 자동완성 스크립트
│   └── README.md                      # 개별 도구 상세 설명서
├── patch-info/
│   ├── patch-info                     # 다중 OS 패키지 정보 및 패치 검색 도구
│   ├── patch-info.completion          # Bash 자동완성 스크립트
│   ├── man/
│   │   └── man1/
│   │       └── patch-info.1           # 표준 Unix 매뉴얼 페이지
│   └── README.md                      # 개별 도구 상세 설명서
├── remove-service/
│   ├── remove-service                 # 시스템 서비스 완전 삭제 도구
│   ├── remove-service.completion      # Bash 자동완성 스크립트
│   └── README.md                      # 개별 도구 상세 설명서
├── ren-files/
│   ├── ren-files                      # 정규식 기반 파일명 일괄 변경 도구
│   ├── ren-files.completion           # Bash 자동완성 스크립트
│   └── README.md                      # 개별 도구 상세 설명서
├── secaudit/
│   └── secaudit.release               # 외부 GitHub Releases(Go 버전) 연동 매니페스트 (sciectl)
├── sys-info/
│   ├── sys-info                       # 시스템 및 디스크 종합 진단 도구
│   ├── sys-info.completion            # Bash 자동완성 스크립트
│   └── README.md                      # 개별 도구 상세 설명서
└── vim-cli/
    ├── vim-cli                        # 지능형 명령어 에디터 실행 도구
    ├── vim-cli.completion             # Bash 자동완성 스크립트
    └── README.md                      # 개별 도구 상세 설명서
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

`sciectl` 도구를 사용하여 원격 저장소 `clone` 없이 개인 환경(`~/.local/bin`) 또는 시스템 전역 경로(`/usr/local/bin`)에 간편하게 설치할 수 있습니다. 설치 시 Bash 자동완성 스크립트도 시스템 표준 경로에 자동으로 등록됩니다.

```bash
# 개인 환경 설치 (~/.local/bin, 사용자 자동완성 등록)
sciectl install --tool sys/cat-cli --target local
sciectl install --tool sys/copy-suffix --target local
sciectl install --tool sys/disk-size --target local
sciectl install --tool sys/patch-info --target local
sciectl install --tool sys/remove-service --target local
sciectl install --tool sys/ren-files --target local
sciectl install --tool sys/secaudit --target local
sciectl install --tool sys/sys-info --target local
sciectl install --tool sys/vim-cli --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool sys/cat-cli --target global
sciectl install --tool sys/copy-suffix --target global
sciectl install --tool sys/disk-size --target global
sciectl install --tool sys/patch-info --target global
sciectl install --tool sys/remove-service --target global
sciectl install --tool sys/ren-files --target global
sciectl install --tool sys/secaudit --target global
sciectl install --tool sys/sys-info --target global
sciectl install --tool sys/vim-cli --target global
```
