# nexus

Sonatype Nexus Repository 다중 인스턴스 설치, 데이터 아카이빙/내보내기, 마이그레이션/임포트, 스냅샷 정리 및 자산 분석을 지원하는 전문 CLI 운영 툴체인 디렉토리입니다.

---

## 🛠️ 제공 도구 목록

| 도구명 | Canonical 경로 | 주요 기능 및 특징 | Bash 자동완성 | 개별 문서 |
| :--- | :--- | :--- | :---: | :---: |
| **nexus-installer** | [`nexus-installer/`](nexus-installer/nexus-installer) | Nexus Repository 설치 및 다중 인스턴스/언인스톨 관리 도구 (원격/로컬 패키지 설치, systemd 등록, 다중 인스턴스 격리, 대화형 완전 삭제) | ✅ 지원 | [상세보기](nexus-installer/README.md) |
| **nexus-maven-export** | [`nexus-maven-export/`](nexus-maven-export/nexus-maven-export) | Nexus Maven 아티팩트 일괄 내보내기/백업 도구 (대용량 저장소 안전 순회, 다중 저장소 지정, 원본 계층 경로 보존) | ✅ 지원 | [상세보기](nexus-maven-export/README.md) |
| **nexus-maven-import** | [`nexus-maven-import/`](nexus-maven-import/nexus-maven-import) | Nexus Maven 아티팩트 일괄 업로드 및 마이그레이션 도구 (저장소 1:1 매핑, 원격 중복 사전 검증, 실패 시 자동 재시도, 체크섬 필터링) | ✅ 지원 | [상세보기](nexus-maven-import/README.md) |
| **nexus-snapshot-manager** | [`nexus-snapshot-manager/`](nexus-snapshot-manager/nexus-snapshot-manager) | Nexus Maven SNAPSHOT 아티팩트 선별 정리 도구 (대화형/옵션형 대상 선택, 버전별 타임스탬프 빌드 보관 개수 제어) | ✅ 지원 | [상세보기](nexus-snapshot-manager/README.md) |
| **nexus-assets-analyze** | [`nexus-assets-analyze/`](nexus-assets-analyze/nexus-assets-analyze) | Nexus 저장소 Asset 통계 및 확장자 분포 분석 도구 (자산 전수 조사, 총 용량/건수 요약, 확장자별 분포 리포트 생성) | ✅ 지원 | [상세보기](nexus-assets-analyze/README.md) |

---

## 📁 디렉토리 구조

```plaintext
nexus/
├── README.md
├── nexus-assets-analyze/
│   ├── README.md
│   ├── nexus-assets-analyze
│   └── nexus-assets-analyze.completion
├── nexus-installer/
│   ├── README.md
│   ├── nexus-installer
│   └── nexus-installer.completion
├── nexus-maven-export/
│   ├── README.md
│   ├── nexus-maven-export
│   └── nexus-maven-export.completion
├── nexus-maven-import/
│   ├── README.md
│   ├── nexus-maven-import
│   └── nexus-maven-import.completion
└── nexus-snapshot-manager/
    ├── README.md
    ├── nexus-snapshot-manager
    └── nexus-snapshot-manager.completion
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
sciectl install --tool nexus/nexus-assets-analyze --target local
sciectl install --tool nexus/nexus-installer --target local
sciectl install --tool nexus/nexus-maven-export --target local
sciectl install --tool nexus/nexus-maven-import --target local
sciectl install --tool nexus/nexus-snapshot-manager --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool nexus/nexus-assets-analyze --target global
sciectl install --tool nexus/nexus-installer --target global
sciectl install --tool nexus/nexus-maven-export --target global
sciectl install --tool nexus/nexus-maven-import --target global
sciectl install --tool nexus/nexus-snapshot-manager --target global
```
