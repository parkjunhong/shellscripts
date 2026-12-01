# java

Java 환경 변수(`JAVA_HOME`) 설정, 버전 전환 및 링크 관리 유틸리티 도구를 제공하는 디렉토리입니다.

---

## 🛠️ 제공 도구 목록

| 도구명 | Canonical 경로 | 주요 기능 및 특징 | Bash 자동완성 | 개별 문서 |
| :--- | :--- | :--- | :---: | :---: |
| **update-java-config** | [`update-java-config/`](update-java-config/update-java-config) | [**Linux**] Linux Java 버전 전환 및 `~/.java_env` 생성 도구 (`update-alternatives` 연동, 물리 경로 역추적, 환경 파일 생성) | ✅ 지원 | [상세보기](update-java-config/README.md) |
| **mac-update-java-config** | [`mac-update-java-config/`](mac-update-java-config/mac-update-java-config) | [**macOS**] macOS `jenv` 기반 Java 버전 전환 도구 (`jenv` 등록 버전 탐색, `jenv global` 및 `JAVA_HOME` 동기화) | ✅ 지원 | [상세보기](mac-update-java-config/README.md) |
| **mac-clean-java-config** | [`mac-clean-java-config/`](mac-clean-java-config/mac-clean-java-config) | [**macOS**] macOS `jenv` 깨진 심볼릭 링크 정리 도구 (깨진 JDK 링크 감지, 삭제 전 목록 확인 및 일괄 정리) | ✅ 지원 | [상세보기](mac-clean-java-config/README.md) |

---

## 📁 디렉토리 구조

```plaintext
java/
├── README.md
├── mac-clean-java-config/
│   ├── README.md
│   ├── mac-clean-java-config
│   └── mac-clean-java-config.completion
├── mac-update-java-config/
│   ├── README.md
│   ├── mac-update-java-config
│   └── mac-update-java-config.completion
└── update-java-config/
    ├── README.md
    ├── update-java-config
    └── update-java-config.completion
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
sciectl install --tool java/mac-clean-java-config --target local
sciectl install --tool java/mac-update-java-config --target local
sciectl install --tool java/update-java-config --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool java/mac-clean-java-config --target global
sciectl install --tool java/mac-update-java-config --target global
sciectl install --tool java/update-java-config --target global
```
