# 📥 IO (Input / Output & Data Processing Scripts)

대용량 텍스트 파일 병합, 특정 행 범위 슬라이싱, CSV 데이터 무결성 검증 및 컬럼별 Nullable 스키마 분석을 지원하는 파일 입출력 및 데이터 처리 유틸리티 스크립트 모음입니다.

---

## 📂 도구 목록 및 디렉토리 구조

모든 도구는 표준 **Canonical Directory** 구조로 배치되어 있으며, 각 디렉토리 내에 독립 실행 스크립트, Bash 자동 완성(`.completion`), 상세 `README.md`를 포함합니다.

| 도구 이름 (Canonical Name) | 주요 역할 및 설명 | 바로가기 |
| :--- | :--- | :---: |
| **`validate-csv`** | 따옴표 이스케이프 고려 CSV 컬럼 수 정합성 전수 검증 및 불량 레코드 격리 | [README](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/io/validate-csv/README.md) |
| **`csv-column-required`** | CSV 컬럼별 빈 값(empty/null) 허용 여부 분석 및 Required 제약조건 판별 | [README](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/io/csv-column-required/README.md) |
| **`concat-files`** | 여러 파일을 단일 파일로 순차 병합하며 특정 문자열 라인 필터링 및 행 수 추적 | [README](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/io/concat-files/README.md) |
| **`cplines`** | 파일의 N번째 행부터 M개 행을 지정 추출 복사하며 진행률 및 소요시간 통계 출력 | [README](file:///home/parkjunhong/dev/bashshell-projects/github/shellscripts/io/cplines/README.md) |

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

`sciectl` 도구를 사용하여 원격 저장소 `clone` 없이 개인 환경(`~/bin`) 또는 시스템 전역 경로(`/usr/local/bin`)에 간편하게 설치할 수 있습니다. 설치 시 Bash 자동완성 스크립트도 시스템 표준 경로에 자동으로 등록됩니다.

```bash
# 개인 환경 설치 (~/bin, 사용자 자동완성 등록)
sciectl install --tool io/concat-files --target local
sciectl install --tool io/cplines --target local
sciectl install --tool io/csv-column-required --target local
sciectl install --tool io/validate-csv --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool io/concat-files --target global
sciectl install --tool io/cplines --target global
sciectl install --tool io/csv-column-required --target global
sciectl install --tool io/validate-csv --target global
```
