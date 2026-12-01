# Sudo & Privilege Management Shell Scripts

리눅스 시스템 계정 및 그룹의 Sudo 권한 정책 관리, `/etc/sudoers.d/` 기반 모듈식 정책 제어 및 `visudo` 사전 문법 검증을 통한 무결성 보장을 제공하는 표준 CLI 관리 도구 모음입니다.

모든 도구는 독립 실행형 Canonical 디렉토리 구조(`sudo/<tool>/<tool>`), 리눅스 표준 Bash 자동완성(`.completion`), 그리고 상세한 개별 `README.md`를 갖추고 있습니다.

---

## 🛠️ 제공 도구 목록

| 도구명 | Canonical 경로 | 주요 기능 및 특징 | Bash 자동완성 | 개별 문서 |
| :--- | :--- | :--- | :---: | :---: |
| **sudoers-cli** | [`sudoers-cli/`](sudoers-cli/sudoers-cli) | 계정/그룹별 Sudoers 정책 파일 생성·병합, 패키지 설치 연동 및 `visudo` 사전 검증·롤백 | ✅ 지원 | [상세보기](sudoers-cli/README.md) |

---

## 📂 디렉토리 구조

```text
sudo/
├── README.md                           # Sudo 도구 종합 안내 (본 문서)
└── sudoers-cli/
    ├── sudoers-cli                    # Sudoers 정책 관리 및 visudo 검증 CLI 도구
    ├── sudoers-cli.completion         # Bash 자동완성 스크립트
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
sciectl install --tool sudo/sudoers-cli --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool sudo/sudoers-cli --target global
```
