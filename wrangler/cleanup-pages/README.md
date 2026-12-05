# cleanup-pages

`cleanup-pages`는 Cloudflare Pages 프로젝트에서 현재 활성 프로덕션 배포(`canonical_deployment`)를 안전하게 보존하고, 나머지 누적 배포판을 Cloudflare REST API v4를 통해 병렬로 일괄 삭제하는 Python 3 기반 CLI 도구입니다.

---

## ✨ 주요 특징

- **활성 프로덕션 배포 자동 보호**: 프로젝트의 `canonical_deployment.id`를 먼저 조회하여 식별되지 않으면 즉시 중단하며, 활성 프로덕션 배포는 절대 삭제하지 않습니다.
- **무의존성 Python 3 표준 라이브러리 구현**: 외부 패키지나 `curl`/`jq` 설치 없이 Python 3.8+ 환경(Linux/macOS)에서 동일하게 동작합니다.
- **배치 단위 병렬 삭제 및 자동 재시도**: `ThreadPoolExecutor`로 동시 요청 수(`--throttle`)를 제어하며, `429 Too Many Requests`(`Retry-After`) 및 `5xx` 일시 오류에 대해 자동 지수 백오프 재시도를 수행합니다.
- **안전한 인증 및 파괴적 작업 보호**:
  - `wrangler` 표준 환경변수(`CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_API_TOKEN`) 및 TTY 마스킹 입력(`getpass`)을 지원하여 프로세스 목록에 토큰이 노출되지 않도록 방지합니다.
  - `--dry-run` 미리보기, 기본 실행 시 `[y/N]` 확인 프롬프트, CI/자동화용 `--yes` 플래그를 제공합니다.
- **유연한 보존 정책 (`--keep`)**: 기본값(`0`)은 활성 프로덕션 배포 1개만 유지하며, 필요 시 최신 배포 `N`개를 추가로 보존할 수 있습니다.

---

## ⚙️ 파라미터 및 환경변수 명세

> [!NOTE]
> 본 도구는 **Long Option** 전용으로 동작하며, Short Option은 지원하지 않습니다.

### 필수 입력 (CLI 옵션 또는 환경변수)

| 파라미터 | 대응 환경변수 | 필수 여부 | 설명 |
| :--- | :--- | :---: | :--- |
| `--project-name <이름>` | `CLOUDFLARE_PAGES_PROJECT` | **필수** | 대상 Cloudflare Pages 프로젝트 이름 |
| `--account-id <ID>` | `CLOUDFLARE_ACCOUNT_ID` | **필수** | Cloudflare 계정 ID |
| `--api-token <토큰>` | `CLOUDFLARE_API_TOKEN` | **필수** | Cloudflare Pages 편집 권한이 있는 API 토큰 (미지정 시 TTY에서 마스킹 입력) |

> [!TIP]
> 보안상 `--api-token` 인자로 직접 넘기기보다 `CLOUDFLARE_API_TOKEN` 환경변수를 사용하거나 대화형 마스킹 입력을 사용하는 것을 권장합니다.

### 선택 옵션

| 파라미터 | 기본값 | 설명 |
| :--- | :---: | :--- |
| `--throttle <정수>` | `5` | 배치 내 동시 병렬 삭제 워커 수 (`1` 이상) |
| `--keep <정수>` | `0` | 활성 프로덕션 배포 외에 최신순으로 추가 보존할 배포 수 (`0` 이상) |
| `--dry-run` | `false` | 실제 삭제 없이 유지 및 삭제 대상 목록만 미리보기 출력 |
| `--yes` | `false` | 삭제 전 확인 프롬프트(`[y/N]`) 생략 (비대화형/CI 환경 필수) |
| `--no-force` | `false` | `DELETE` 호출 시 `?force=true` 쿼리 파라미터 생략 (기본은 강제 삭제 활성) |
| `--timeout <초>` | `30` | HTTP 요청 타임아웃 (`1` 이상) |
| `--retries <횟수>` | `3` | HTTP `429`/`5xx`/네트워크 일시 오류 최대 재시도 횟수 (`0` 이상) |
| `--quiet` | `false` | 진행 중 상세 로그 최소화 |
| `--version` | - | 스크립트 버전 정보 출력 |
| `--help` | - | 도움말 및 옵션 안내 출력 |

---

## 🚀 사용 예시

### 1. 환경변수 인증 후 Dry-run 미리보기 (권장)
```bash
export CLOUDFLARE_ACCOUNT_ID="your-account-id"
export CLOUDFLARE_API_TOKEN="your-api-token"

cleanup-pages --project-name my-pages-app --dry-run
```

### 2. 활성 프로덕션 배포 1개만 남기고 대화형 확인 후 삭제
```bash
cleanup-pages --project-name my-pages-app --throttle 5
```

### 3. CI/CD 또는 크론잡에서 확인 없이 자동 정리
```bash
cleanup-pages --project-name my-pages-app --throttle 5 --yes
```

### 4. 활성 프로덕션 외 최근 배포 3개 추가 보존
```bash
cleanup-pages --project-name my-pages-app --keep 3 --yes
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

`sciectl` 도구를 사용하여 개인 실행 경로(`~/.local/bin`) 또는 시스템 전역 경로에 간편하게 설치할 수 있습니다. 설치 시 Bash 자동완성 스크립트와 `man` 페이지도 시스템 표준 경로에 자동으로 등록됩니다.

```bash
# 개인 환경 설치 (~/.local/bin, 사용자 자동완성 및 man 페이지 등록)
sciectl install --tool wrangler/cleanup-pages --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool wrangler/cleanup-pages --target global
```
