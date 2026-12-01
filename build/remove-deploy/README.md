# remove-deploy

지정된 디렉토리 하위의 프로젝트들을 탐색하여 컴파일 산출물(`target/`)은 유지하면서 배포 디렉토리인 `deploy/`만 선별적으로 안전하게 삭제하는 전문 배포 디렉토리 정리 도구입니다.

---

## ✨ 주요 특징

- **배포 산출물 선별 정리**: 재컴파일 부담이 있는 `target/` 디렉토리는 보존하면서 이전 배포 결과물(`deploy/`)만 깔끔하게 제거합니다.
- **프로젝트 루트 자동 감지**: `.git` 디렉토리 또는 `.project` 파일이 위치한 프로젝트 단위 디렉토리만 정확하게 식별합니다.
- **실시간 터미널 진행률 표시**: 대량의 마이크로서비스 또는 다중 프로젝트 디렉토리 처리 시 실시간 작업 진행률(`draw_progress`)을 제공합니다.
- **결과 통계 리포팅**: 탐색된 프로젝트 총 개수와 삭제된 `deploy` 디렉토리 수를 명확하게 요약하여 출력합니다.
- **Bash 자동완성 지원**: 디렉토리 경로 완성 및 옵션 추천을 원활하게 제공합니다.

---

## ⚙️ 파라미터 명세

| 파라미터 | 필수 여부 | 설명 |
| :--- | :---: | :--- |
| `--directory <경로>` | **필수** | 탐색 및 정리를 시작할 기준 루트 디렉토리 경로 |
| `--help` | 선택 | 도구 사용법 및 도움말을 출력합니다. |

---

## 🚀 사용 예시

### 1. 대상 디렉토리 하위 배포 폴더 일괄 정리
```bash
remove-deploy --directory /home/user/workspace/microservices
```

### 2. 현재 작업 경로 기준 실행
```bash
remove-deploy --directory .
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

`sciectl` 도구를 사용하여 개인 실행 경로(`~/.local/bin`) 또는 시스템 전역 경로에 간편하게 설치할 수 있습니다. 설치 시 Bash 자동완성 스크립트도 시스템 표준 경로에 자동으로 등록됩니다.

```bash
# 개인 환경 설치 (~/.local/bin, 사용자 자동완성 등록)
sciectl install --tool build/remove-deploy --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool build/remove-deploy --target global
```
