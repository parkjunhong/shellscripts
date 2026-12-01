# shellscripts

다양한 리눅스/유닉스 환경에서 시스템 엔지니어링, 개발, 빌드, 배포, 네트워크 및 Git 형상 관리를 자동화하기 위해 개발된 셸 스크립트 모음 저장소입니다.

모든 도구는 독립 실행형 Canonical 디렉토리 구조와 Bash 자동완성(`.completion`) 파일을 지원합니다.

---

## 🛠️ 제공 도구 카테고리

| 카테고리 | 설명 | 주요 제공 도구 |
| :--- | :--- | :--- |
| [**`env/`**](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/env/README.md) | 목적별 카탈로그 기반 서버/개발 환경 통합 프로비저닝 및 패키지 제어 도구 | `sciectl` |
| [**`utils/`**](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/utils/README.md) | 범용 유틸리티 및 스크립트 패키지 관리 도구 | `scriptctl`, `grep-files`, `replace-files` 등 |
| [**`git/`**](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/git/README.md) | Git 형상 관리 및 다중 저장소 일괄 제어 도구 | `git-commit`, `git-status-all`, `git-branch-cmd` 등 |
| [**`net/`**](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/net/README.md) | 네트워크 인터페이스, 방화벽 및 SSH 연결 제어 도구 | `sshctl`, `ps-port`, `fwc-cli`, `scp-dir` 등 |
| [**`security/`**](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/security/README.md) | SSL/TLS 인증서 관리 및 해시 암호화 유틸리티 | `ssl-inst`, `ssl-del`, `authelia-crypto-hash` |
| [**`build/`**](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/build/README.md) | 프로젝트 빌드 부산물(`deploy`, `target`) 일괄 정리 및 배포 실행 도구 | `clean-project`, `remove-deploy`, `deploy-profile` |
| [**`maven/`**](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/maven/README.md) | Apache Maven 빌드 오케스트레이션, 버전 스위칭 및 사설 저장소 배포 | `build-mvn-package`, `build-deploy-all`, `mvn-deploy`, `update-mvn-config`, `upload-mvn-dependencies` |
| [**`io/`**](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/io/README.md) | 파일 병합, 라인 추출, CSV 유효성 검증 및 I/O 처리 도구 | `validate-csv`, `csv-column-required`, `concat-files`, `cplines` |
| [**`sudo/`**](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/sudo/README.md) | Sudoers 정책 생성·병합 및 visudo 사전 검증 관리 도구 | `sudoers-cli` |
| [**`sys/`**](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/sys/README.md) | 시스템 진단, 디스크 용량 초고속 분석, 백업 및 서비스 완전 삭제 | `disk-size`, `sys-info`, `remove-service`, `copy-suffix`, `vim-cli` 등 |
| [**`ai-agent/`**](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/ai-agent/README.md) | AI-Agent 스킬(`skill`) 및 규칙(`rule`) 생성·참조·관리 도구 | `asr-cli` |

---

## 🚀 도구 및 Bash 자동완성 설치 (`sciectl` / `scriptctl`)

본 저장소의 모든 스크립트, Bash 자동완성(`.completion`) 및 `man` 매뉴얼 페이지는 통합 프로비저닝 도구인 [**`sciectl`**](env/sciectl/README.md)을 통해 원격 저장소 `clone` 없이 간편하게 설치·업데이트·관리하는 것을 기본 원칙으로 합니다.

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

```bash
# 1. 개별 도구 설치 (개인 환경 ~/.local/bin, 기본값)
sciectl install --tool <카테고리>/<도구명> --target local

# 2. 개별 도구 설치 (시스템 전역 /usr/local/bin)
sciectl install --tool <카테고리>/<도구명> --target global

# 3. 카탈로그 단위 일괄 설치 (예: default-server, docker, git 등)
sciectl install --catalog <카탈로그ID>
```

> [!NOTE]
> 저장소를 로컬에 `clone`하여 스크립트를 직접 개발·수정하는 경우에는 로컬 등록 도구인 [**`scriptctl`**](utils/scriptctl/README.md)을 사용할 수 있습니다.
> ```bash
> chmod +x utils/scriptctl/scriptctl
> ./utils/scriptctl/scriptctl install --script <카테고리>/<도구명>/<도구명> --target local
> ```
