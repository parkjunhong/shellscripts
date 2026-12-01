# fail2ban

Fail2ban 보안 침입 차단 및 IP 관리 유틸리티 도구를 제공하는 디렉토리입니다.

---

## 🛠️ 제공 도구 목록

| 도구명 | Canonical 경로 | 주요 기능 및 특징 | Bash 자동완성 | 개별 문서 |
| :--- | :--- | :--- | :---: | :---: |
| **fail2ban-unbanip** | [`fail2ban-unbanip/`](fail2ban-unbanip/fail2ban-unbanip) | Fail2ban Jail 차단 현황 조회 및 대화형 IP 차단 해제 도구 (활성 Jail 및 차단 IP 목록 테이블 시각화, 대화형 번호 선택 해제, 다중 IP 일괄 해제, 실시간 결과 검증) | ✅ 지원 | [상세보기](fail2ban-unbanip/README.md) |

---

## 📁 디렉토리 구조

```plaintext
fail2ban/
├── README.md
└── fail2ban-unbanip/
    ├── README.md
    ├── fail2ban-unbanip
    └── fail2ban-unbanip.completion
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
sciectl install --tool fail2ban/fail2ban-unbanip --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool fail2ban/fail2ban-unbanip --target global
```
