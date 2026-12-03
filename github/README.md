# 🐙 GitHub 스크립트 및 모듈 (`shellscripts/github`)

GitHub REST API 연동을 위한 참조 모듈 스크립트를 관리하는 디렉토리입니다.

---

## 🧩 호출/참조형 모듈 스크립트 (`*.sh`)

다른 상위 스크립트에서 `source` 하거나 원격 로드하여 사용하는 모듈 스크립트입니다. 참조 경로 호환성을 위해 디렉토리 루트에 `.sh` 확장자를 유지한 채 배치됩니다.

### 1. `git-branch-module-github-api.sh` (이관 완료)

* **안내**: 기존 [`git/git-branch-cmd`](../git/git-branch/README.md)와 함께 사용되던 GitHub API 모듈은 [`git/git-branch`](../git/git-branch/git-branch) 내부 함수로 통합 이관되었습니다.

---

## 💡 모듈 사용 및 도구 설치 안내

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

### 2. 상위 도구 설치

본 디렉토리의 스크립트는 다른 CLI 도구(예: `git-branch-cmd`)에서 내부적으로 호출/`source`하는 공통 모듈입니다. 따라서 단독 실행 도구로 설치하지 않으며, 이 모듈을 활용하는 상위 도구는 `sciectl` 도구를 통해 설치합니다:

```bash
# 상위 도구(git-branch-cmd) 설치 예시
sciectl install --tool git/git-branch-cmd --target local
```
