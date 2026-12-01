# db

데이터베이스 백업, 복원 및 마이그레이션 유틸리티 도구를 제공하는 디렉토리입니다.

---

## 🛠️ 제공 도구 목록

| 도구명 | Canonical 경로 | 주요 기능 및 특징 | Bash 자동완성 | 개별 문서 |
| :--- | :--- | :--- | :---: | :---: |
| **mariadb-backup** | [`mariadb-backup/`](mariadb-backup/mariadb-backup) | MariaDB 전체 데이터베이스 백업 도구 (전체 DB 덤프, gzip 압축, 보관 주기 초과 백업 자동 삭제) | ✅ 지원 | [상세보기](mariadb-backup/README.md) |
| **mariadb-restore** | [`mariadb-restore/`](mariadb-restore/mariadb-restore) | MariaDB 데이터베이스 복원 도구 (복원 전 사전 안전 백업, 대화형 파일 선택 및 직접 파일 복원 지원) | ✅ 지원 | [상세보기](mariadb-restore/README.md) |
| **h2-db-migrate** | [`h2-db-migrate/`](h2-db-migrate/h2-db-migrate) | H2 데이터베이스 버전 마이그레이션 도구 (대화형 마이그레이션/추출/복원, 버전 간 호환 처리 및 자동 롤백) | ✅ 지원 | [상세보기](h2-db-migrate/README.md) |

---

## 📁 디렉토리 구조

```plaintext
db/
├── README.md
├── h2-db-migrate/
│   ├── README.md
│   ├── h2-db-migrate
│   └── h2-db-migrate.completion
├── mariadb-backup/
│   ├── README.md
│   ├── mariadb-backup
│   └── mariadb-backup.completion
└── mariadb-restore/
    ├── README.md
    ├── mariadb-restore
    └── mariadb-restore.completion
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
sciectl install --tool db/h2-db-migrate --target local
sciectl install --tool db/mariadb-backup --target local
sciectl install --tool db/mariadb-restore --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool db/h2-db-migrate --target global
sciectl install --tool db/mariadb-backup --target global
sciectl install --tool db/mariadb-restore --target global
```
