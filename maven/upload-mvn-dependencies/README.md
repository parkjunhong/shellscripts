# upload-mvn-dependencies

로컬 Maven 캐시(`~/.m2/repository`) 또는 특정 디렉토리에 저장된 아티팩트(`jar`, `war`, `pom` 등)를 탐색하여 사설 원격 Maven 저장소(Nexus, Artifactory 등)의 Releases 및 Snapshots 저장소에 일괄 업로드(`mvn deploy:deploy-file`)하는 마이그레이션 및 동기화 도구입니다.

---

## ✨ 주요 특징

- **로컬 아티팩트 일괄 업로드**: 망분리 환경 구축이나 원격 저장소 마이그레이션 시 로컬 의존성을 일괄 배포할 수 있습니다.
- **릴리즈/스냅샷 자동 분기**: 아티팩트의 버전에 `SNAPSHOT` 표기가 포함되어 있는지 여부를 감지하여 지정된 릴리즈 또는 스냅샷 저장소 엔드포인트로 자동 분류하여 전송합니다.
- **메타데이터 자동 추출**: 디렉토리 구조 및 `pom.xml` 정보를 기반으로 `groupId`, `artifactId`, `version`, `packaging` 정보를 자동 추출하여 배포합니다.
- **안전한 실행 분리 (`--run`)**: 기본 실행 시에는 파라미터 및 대상 경로를 검증하여 설정 정보를 브리핑하고, 명시적으로 `--run` 옵션을 지정했을 때만 실제 업로드를 수행하여 오배포를 방지합니다.

---

## ⚙️ 파라미터 명세

| 파라미터 | 필수 여부 | 기본값 | 설명 |
| :--- | :---: | :---: | :--- |
| `--url <url>` | **필수** | - | Maven 저장소 루트 URL (예: `http://nexus.local:8081`) |
| `--releases <path>` | **필수** | - | 릴리즈 아티팩트 저장소 경로 (예: `repository/maven-releases`) |
| `--snapshots <path>` | **필수** | - | 스냅샷 아티팩트 저장소 경로 (예: `repository/maven-snapshots`) |
| `--m2_dir <path>` | **필수** | - | 업로드 대상 의존성 파일들이 위치한 로컬 디렉토리 경로 |
| `--run` | 선택 | 비활성 | 실제 아티팩트 업로드를 수행합니다. (미지정 시 파라미터 검증만 수행) |
| `--help` | 선택 | - | 사용법 및 옵션 도움말을 출력합니다. |

---

## 🚀 사용 예시

### 1. 설정값 검증 (Dry-run 성격의 브리핑)
```bash
upload-mvn-dependencies \
  --url http://192.168.0.10:8081 \
  --releases repository/maven-releases \
  --snapshots repository/maven-snapshots \
  --m2_dir ~/.m2/repository
```

### 2. 실제 의존성 일괄 업로드 실행
```bash
upload-mvn-dependencies \
  --url http://192.168.0.10:8081 \
  --releases repository/maven-releases \
  --snapshots repository/maven-snapshots \
  --m2_dir ~/.m2/repository \
  --run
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
sciectl install --tool maven/upload-mvn-dependencies --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool maven/upload-mvn-dependencies --target global
```
