# 🔒 Security (Security & Certificate Management Scripts)

SSL/TLS 인증서 다운로드·설치·삭제 라이프사이클 관리 및 보안 인증 시스템(Authelia) 암호화 해시 생성을 지원하는 보안 관리 유틸리티 스크립트 모음입니다.

---

## 📂 도구 목록 및 디렉토리 구조

모든 도구는 표준 **Canonical Directory** 구조로 배치되어 있으며, 각 디렉토리 내에 독립 실행 스크립트, Bash 자동 완성(`.completion`), 상세 `README.md`를 포함합니다.

| 도구 이름 (Canonical Name) | 주요 역할 및 설명 | 바로가기 |
| :--- | :--- | :---: |
| **`authelia-crypto-hash`** | Docker 기반 Authelia 암호화 해시(Argon2, bcrypt, scrypt 등) 안전 생성 | [README](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/security/authelia-crypto-hash/README.md) |
| **`ssl-inst`** | 원격 SSL/TLS 서버 인증서 다운로드 및 Java / IDE cacerts 자동 등록 | [README](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/security/ssl-inst/README.md) |
| **`ssl-del`** | Java TrustStore 및 추가 cacerts 파일에서 특정 인증서 별칭 일괄 삭제 | [README](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/security/ssl-del/README.md) |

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
# 1. 카탈로그 일괄 설치 (개인 환경 ~/bin)
sciectl install --catalog security --target local

# 2. 개별 도구 설치 (개인 환경 ~/bin, 사용자 자동완성 등록)
sciectl install --tool security/authelia-crypto-hash --target local
sciectl install --tool security/ssl-del --target local
sciectl install --tool security/ssl-inst --target local

# 3. 개별 도구 설치 (시스템 전역 /usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool security/authelia-crypto-hash --target global
sciectl install --tool security/ssl-del --target global
sciectl install --tool security/ssl-inst --target global
```
