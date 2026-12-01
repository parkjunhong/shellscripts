# Maven Shell Scripts & Automation Tools

Apache Maven 기반 프로젝트의 빌드, 일괄 배포, 아티팩트 저장소 마이그레이션 및 시스템 다중 Maven 버전 스위칭을 지원하는 표준 CLI 자동화 도구 모음입니다.

모든 도구는 독립 실행형 Canonical 디렉토리 구조(`maven/<tool>/<tool>`)와 Bash 자동완성(`.completion`) 및 개별 `README.md`를 갖추고 있습니다.

---

## 🛠️ 제공 도구 목록

| 도구명 | Canonical 경로 | 주요 기능 및 특징 | Bash 자동완성 | 개별 문서 |
| :--- | :--- | :--- | :---: | :---: |
| **build-mvn-package** | [`build-mvn-package/`](build-mvn-package/build-mvn-package) | 사용자 정의 프로파일 기반 클린 빌드, 소스 최신화, 테스트 제어 및 자동 배포 연동 | ✅ 지원 | [상세보기](build-mvn-package/README.md) |
| **build-deploy-all** | [`build-deploy-all/`](build-deploy-all/build-deploy-all) | 하위 모든 Maven 프로젝트(`pom.xml`)를 감지하여 순차 일괄 빌드 및 배포 | ✅ 지원 | [상세보기](build-deploy-all/README.md) |
| **mvn-deploy** | [`mvn-deploy/`](mvn-deploy/mvn-deploy) | 표준 `mvn clean deploy` 기반 스냅샷 갱신, 테스트 생략, 설정/프로파일 및 Dry-run 지원 | ✅ 지원 | [상세보기](mvn-deploy/README.md) |
| **update-mvn-config** | [`update-mvn-config/`](update-mvn-config/update-mvn-config) | `/opt`에 설치된 다중 Maven 버전 대화형 선택 및 환경변수(`M2_HOME`, `PATH`) 즉시 갱신 | ✅ 지원 | [상세보기](update-mvn-config/README.md) |
| **upload-mvn-dependencies** | [`upload-mvn-dependencies/`](upload-mvn-dependencies/upload-mvn-dependencies) | 로컬 Maven 캐시의 아티팩트들을 원격 사설 저장소(Releases/Snapshots)로 일괄 업로드 | ✅ 지원 | [상세보기](upload-mvn-dependencies/README.md) |

---

## 📂 디렉토리 구조

```text
maven/
├── README.md                           # Maven 도구 종합 안내 (본 문서)
├── build-deploy-all/
│   ├── build-deploy-all               # 다중 프로젝트 일괄 빌드 오케스트레이션 도구
│   ├── build-deploy-all.completion    # Bash 자동완성 스크립트
│   └── README.md                      # 개별 도구 상세 설명서
├── build-mvn-package/
│   ├── build-mvn-package              # 단일 프로젝트 프로파일 빌드 및 배포 연동 도구
│   ├── build-mvn-package.completion   # Bash 자동완성 스크립트
│   └── README.md                      # 개별 도구 상세 설명서
├── mvn-deploy/
│   ├── mvn-deploy                     # Maven 원격 배포 헬퍼 CLI 도구
│   ├── mvn-deploy.completion          # Bash 자동완성 스크립트
│   └── README.md                      # 개별 도구 상세 설명서
├── update-mvn-config/
│   ├── update-mvn-config              # 시스템 Maven 버전 대화형 스위칭 도구
│   ├── update-mvn-config.completion   # Bash 자동완성 스크립트
│   └── README.md                      # 개별 도구 상세 설명서
└── upload-mvn-dependencies/
    ├── upload-mvn-dependencies        # 로컬 아티팩트 원격 저장소 일괄 업로드 도구
    ├── upload-mvn-dependencies.completion # Bash 자동완성 스크립트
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
sciectl install --tool maven/build-deploy-all --target local
sciectl install --tool maven/build-mvn-package --target local
sciectl install --tool maven/mvn-deploy --target local
sciectl install --tool maven/update-mvn-config --target local
sciectl install --tool maven/upload-mvn-dependencies --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool maven/build-deploy-all --target global
sciectl install --tool maven/build-mvn-package --target global
sciectl install --tool maven/mvn-deploy --target global
sciectl install --tool maven/update-mvn-config --target global
sciectl install --tool maven/upload-mvn-dependencies --target global
```
