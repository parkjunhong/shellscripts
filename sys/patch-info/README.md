# 🛡️ patch-info

다양한 Linux 배포판(Ubuntu, Debian, RHEL, Rocky Linux, AlmaLinux, CentOS, Fedora, openSUSE, SLES, Arch Linux, Alpine Linux) 및 macOS 환경에서 **패키지 설치 상태를 독립적으로 검사**하거나, OS 벤더의 **보안 권고사항 번호(USN, RHSA, DSA 등)를 입력받아 연관된 CVE 목록을 자동으로 추출하고 체인지로그 내 보안 패치 적용 여부를 블록 단위로 정밀 감사**하는 통합 시스템 CLI 도구입니다.

---

## ✨ 주요 특징

- **OS 권고사항 번호(OSS Number) 기반 연관 CVE 자동 추출**:
  - 수많은 CVE 번호를 일일이 찾아서 입력할 필요 없이, OS 보안 공지 번호(`USN-9159-1`, `RHSA-2021:4356` 등)만 입력하면 도구가 공식 보안 CLI 엔진을 연계하여 **연관 CVE 목록을 자동으로 파싱·추출**합니다.
- **패키지 검사와 보안 감사의 완전한 독립성**:
  - `--package`: 패키지 설치 여부, 빌드 버전, 아키텍처를 표 형태로 깔끔하게 점검 (단독 사용 가능).
  - `--oss-number`: OS 권고 번호 기반 CVE 자동 추출 및 시스템 보안 패치 상태 감사 (단독 사용 가능).
  - 두 옵션을 함께 사용하여 종합 감사 보고서 모드로도 활용 가능.
- **완전한 체인지로그 블록 단위 정밀 파서**:
  - 단순 행 단위 grep으로 인한 문맥 잘림(이전 항목 꼬리 줄 유출) 현상을 원천 차단하고, 매칭된 보안 패치 블록(`* SECURITY UPDATE: ...`) 전체를 온전하게 추출하여 출력.
- **시스템 무변경(Read-Only) 절대 안전 보장**:
  - Ubuntu 환경에서 `pro fix` 실행 시 `--dry-run` 플래그를 하드코딩 격리하여 패키지 임의 설치를 원천 방지하며, RHEL/Rocky(`dnf updateinfo info`), openSUSE(`zypper patch-info`) 등 타 배포판 역시 순수 조회 전용 명령어를 실행합니다.
- **Bash Completion 동적 자동완성**:
  - `--package` 뒤에는 현재 시스템에 설치된 패키지 목록을 실시간 제안하고, `--oss-number` 뒤에는 표준 권고 접두사(`USN-`, `RHSA-`, `CVE-` 등)를 추천.

---

## ⚙️ 파라미터 명세

모든 옵션은 **Long Option 전용**으로 동작합니다.

| 옵션명 | 인자 형식 | 필수 여부 | 기본값 | 설명 |
| :--- | :--- | :---: | :---: | :--- |
| `--package` | `<이름...>` | 선택 | - | 설치 여부 및 버전을 검사할 패키지명 (단독 실행 가능, 공백·콤마(`,`)로 여러 개 지정 가능) |
| `--oss-number` | `<번호...>` | 선택 | - | 감사할 OS 보안 권고사항 번호(USN, RHSA, DSA 등) 또는 CVE 번호 (단독 실행 가능, 공백·콤마(`,`)로 여러 개 지정 가능) |
| `--show-changelog` | 없음 | 선택 | `false` | 필터링 없이 패키지의 전체 체인지로그 텍스트 출력 (`--package` 필요) |
| `--output` | `<파일 경로>` | 선택 | - | 감사 보고서를 요약 우선 순서(헤더/1단계 &rarr; 4단계 &rarr; 3단계 &rarr; 2단계)로 파일에 저장 |
| `--offline` | 없음 | 선택 | `false` | 폐쇄망 등 외부 인터넷 단절 환경에서 외부 API·원격 저장소 접속 대기 없이 로컬 캐시·체인지로그만으로 신속하게 검사 |
| `--verbose` | 없음 | 선택 | `false` | OS 감지, 실행 명령어, 파싱 통계 등 상세 디버그 로그 출력 |
| `--help` | 없음 | 선택 | - | 도움말 메시지 출력 및 종료 |

---

## 📋 주요 OS별 공식 보안 권고사항(Security Advisory) 규격

`--oss-number` 옵션은 각 운영체제 벤더의 공식 보안 권고 식별자를 입력받아 연관된 CVE 목록을 자동으로 추출합니다.

| 운영체제 (OS / 배포판) | 공식 보안 권고 명칭 (Official Advisory Name) | 식별자 포맷 규격 | 예시 | 비고 |
| :--- | :--- | :--- | :--- | :--- |
| **Ubuntu** | Ubuntu Security Notice (**USN**) | `USN-<seq>-<rev>` | `USN-9159-1`, `USN-9173-1` | 공식 REST API 및 `pro fix` 연동 |
| **Debian** | Debian Security Advisory (**DSA**)<br>Debian LTS Advisory (**DLA**) | `DSA-<seq>-<rev>`<br>`DLA-<seq>-<rev>` | `DSA-5480-1`<br>`DLA-3600-1` | Debian Security Tracker 연동 |
| **RHEL** (Red Hat) | Red Hat Security Advisory (**RHSA**) | `RHSA-YYYY:####` | `RHSA-2024:1234` | DNF `updateinfo` 연동 |
| **Rocky Linux** | Rocky Linux Security Advisory (**RLSA**) | `RLSA-YYYY:####` | `RLSA-2024:1234` | DNF `updateinfo` 연동 |
| **AlmaLinux** | AlmaLinux Security Advisory (**ALSA**) | `ALSA-YYYY:####` | `ALSA-2024:1234` | DNF `updateinfo` 연동 |
| **openSUSE / SLES** | SUSE / openSUSE Security Update (**SU**) | `openSUSE-SU-YYYY:####-1`<br>`SUSE-SU-YYYY:####-1` | `openSUSE-SU-2024:0123-1` | Zypper `patch-info` 연동 |
| **Arch Linux** | Arch Security Advisory (**ASA**) | `ASA-YYYYMM-##` | `ASA-202403-1` | `arch-audit` 연계 |
| **Alpine Linux** | Alpine Secfixes (CVE 기반 직접 관리) | `CVE-YYYY-#####` | `CVE-2024-1234` | `secfixes.json` CVE 직접 추적 |
| **macOS** (Apple) | Apple Security Update Article (**HT**) | `HT######` 또는 `CVE-YYYY-#####` | `HT214106` | 공식 보안 릴리즈 문서 연계 |
| **공통 (전체)** | Common Vulnerabilities and Exposures (**CVE**) | `CVE-YYYY-#####` | `CVE-2026-123633` | 모든 OS에서 단독 CVE 지정 가능 |

---

## 🚀 사용 예시

### 1) 패키지 설치 여부 및 버전만 독립적으로 검사
```bash
patch-info --package nginx nginx-core nginx-common
```

### 2) OS 보안 권고 번호만 지정하여 연관 CVE 자동 추출 및 패치 감사
```bash
patch-info --oss-number USN-9159-1
```

### 3) 패키지 설치 검사 및 보안 권고사항 종합 감사 (복합 실행)
```bash
patch-info --package nginx nginx-core nginx-common --oss-number USN-9159-1
```

### 4) 복수 권고 번호 및 CVE 번호 직접 지정 감사
```bash
patch-info --oss-number USN-9159-1 RHSA-2021:4356 CVE-2026-123633 --verbose
```

### 5) 오프라인 모드로 로컬 캐시/파일에서만 검사 (폐쇄망)
```bash
patch-info --package sudo --oss-number USN-4966-1 --offline
```

### 6) 특정 패키지의 전체 체인지로그 열람
```bash
patch-info --package nginx --show-changelog
```

### 7) 감사 보고서를 요약 우선 순서로 파일에 저장
```bash
patch-info --oss-number CVE-2026-123007,CVE-2026-123633 --output ./audit-report.txt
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
sciectl install --tool sys/patch-info --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool sys/patch-info --target global
```
