# wrangler

Cloudflare Workers/Pages 및 D1 데이터베이스 개발, 로컬 서버 구동, 스키마 초기화 및 마이그레이션을 지원하는 유틸리티 도구 디렉토리입니다.

---

## 🛠️ 제공 도구 목록

| 도구명 | Canonical 경로 | 주요 기능 및 특징 | Bash 자동완성 | 개별 문서 |
| :--- | :--- | :--- | :---: | :---: |
| **cleanup-pages** | [`cleanup-pages/`](cleanup-pages/cleanup-pages) | Cloudflare Pages 배포판 정리 도구 (활성 프로덕션 배포 유지, 나머지 배포판 병렬 삭제, `--dry-run`, `--keep`, 429 자동 재시도) | ✅ 지원 | [상세보기](cleanup-pages/README.md) |
| **start-wrangler** | [`start-wrangler/`](start-wrangler/start-wrangler) | Cloudflare Pages 개발 서버(`wrangler pages dev`) 구동 도구 (경로 검증, 바인딩 IP 파라미터화(`--ip`), 로컬 HTTPS 개발 환경 연동) | ✅ 지원 | [상세보기](start-wrangler/README.md) |
| **init-wrangler-d1** | [`init-wrangler-d1/`](init-wrangler-d1/init-wrangler-d1) | Cloudflare D1 데이터베이스 스키마 초기화 및 데이터 백업 도구 (로컬/원격/전체 D1 스키마 배포, 원격 D1 데이터 로컬 마이그레이션 백업) | ✅ 지원 | [상세보기](init-wrangler-d1/README.md) |
| **migration-d1-init-scheme** | [`migration-d1-init-scheme/`](migration-d1-init-scheme/migration-d1-init-scheme) | D1 SQL 마이그레이션용 DROP TABLE 자동 주입 전처리 도구 (CREATE TABLE 앞 DROP TABLE 구문 자동 삽입, 안전한 덮어쓰기 제어) | ✅ 지원 | [상세보기](migration-d1-init-scheme/README.md) |

---

## 📁 디렉토리 구조

```plaintext
wrangler/
├── README.md
├── cleanup-pages/
│   ├── README.md
│   ├── cleanup-pages
│   ├── cleanup-pages.completion
│   └── man/
│       └── man1/
│           └── cleanup-pages.1
├── init-wrangler-d1/
│   ├── README.md
│   ├── init-wrangler-d1
│   └── init-wrangler-d1.completion
├── migration-d1-init-scheme/
│   ├── README.md
│   ├── migration-d1-init-scheme
│   └── migration-d1-init-scheme.completion
└── start-wrangler/
    ├── README.md
    ├── start-wrangler
    └── start-wrangler.completion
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
sciectl install --tool wrangler/cleanup-pages --target local
sciectl install --tool wrangler/init-wrangler-d1 --target local
sciectl install --tool wrangler/migration-d1-init-scheme --target local
sciectl install --tool wrangler/start-wrangler --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool wrangler/cleanup-pages --target global
sciectl install --tool wrangler/init-wrangler-d1 --target global
sciectl install --tool wrangler/migration-d1-init-scheme --target global
sciectl install --tool wrangler/start-wrangler --target global
```
