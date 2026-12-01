# 🦊 GitLab 스크립트 및 모듈 (`shellscripts/gitlab`)

GitLab 프로젝트 일괄 복제 CLI 도구 및 GitLab API 연동 참조 모듈을 관리하는 디렉토리입니다.

---

## 🛠️ 제공 도구 목록

| 도구명 | Canonical 경로 | 주요 기능 및 특징 | Bash 자동완성 | 개별 문서 |
| :--- | :--- | :--- | :---: | :---: |
| **gitlab-clone** | [`gitlab-clone/`](gitlab-clone/gitlab-clone) | GitLab REST API(v4)를 통해 대상 그룹 및 하위 서브그룹을 재귀 탐색하여 전체 프로젝트를 일괄 복제하는 핵심 CLI 도구 | ✅ 지원 | [상세보기](gitlab-clone/README.md) |
| **clone-gitlab-projects** | [`clone-gitlab-projects/`](clone-gitlab-projects/clone-gitlab-projects) | 원격 `gitlab-clone` 스크립트의 무결성 검증·자동 업데이트를 수행하고 사전 정의된 URL/PAT를 주입하여 실행하는 래퍼 도구 | ✅ 지원 | [상세보기](clone-gitlab-projects/README.md) |

---

## 🧩 호출/참조형 모듈 스크립트 (`*.sh`)

다른 상위 스크립트에서 `source` 하거나 원격 로드하여 사용하는 모듈 스크립트입니다. 참조 경로 호환성을 위해 디렉토리 루트에 `.sh` 확장자를 유지한 채 배치됩니다.

### 1. [`git-branch-module-gitlab-api.sh`](./git-branch-module-gitlab-api.sh)

* **용도**: [`git/git-branch-cmd/git-branch-cmd`](../git/git-branch-cmd/git-branch-cmd) 등 브랜치 제어 스크립트에서 GitLab 저장소의 브랜치 보호(Protected Branch) 및 기본 브랜치(Default Branch) 설정을 제어할 때 호출하는 API 모듈입니다.
* **요구 사항**: 시스템에 GitLab 공식 CLI 도구인 `glab`이 설치 및 인증되어 있어야 합니다 (`jq` 없이 POSIX/표준 텍스트 처리만으로 동작).
* **제공 함수 명세**:

| 함수명 | 파라미터 | 설명 |
| :--- | :--- | :--- |
| `api_gitlab_protect_branch` | `$1`: 브랜치명 | 지정한 브랜치를 보호 브랜치로 설정 (`push_access_level=0`, `merge_access_level=40`, `allow_force_push=false`, 이미 보호된 `409` 응답 시 멱등성 보장) |
| `api_gitlab_unprotect_branch` | `$1`: 브랜치명 | 지정한 브랜치의 보호 설정을 해제 (`/` 포함 브랜치명 URL 인코딩 자동 처리, 미존재 `404` 응답 시 멱등성 보장) |
| `api_gitlab_show_protected` | 없음 | 현재 저장소에 설정된 보호된 브랜치 이름 목록을 개행으로 구분하여 반환 |
| `api_gitlab_set_default` | `$1`: 브랜치명 | 저장소의 기본 브랜치(`default_branch`)를 지정한 브랜치로 변경 |
| `api_gitlab_show_default` | 없음 | 현재 저장소의 기본 브랜치(`default_branch`) 이름을 반환 |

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
# 1. 카탈로그 일괄 설치 (개인 환경 ~/.local/bin)
sciectl install --catalog gitlab --target local

# 2. 개별 도구 설치 (개인 환경 ~/.local/bin, 사용자 자동완성 등록)
sciectl install --tool gitlab/clone-gitlab-projects --target local
sciectl install --tool gitlab/gitlab-clone --target local

# 3. 개별 도구 설치 (시스템 전역 /usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool gitlab/clone-gitlab-projects --target global
sciectl install --tool gitlab/gitlab-clone --target global
```
