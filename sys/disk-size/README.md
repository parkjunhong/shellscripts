# disk-size

대상 디렉토리 또는 파일의 디스크 점유 용량을 Python 표준 라이브러리(`os.scandir`) 기반 단일 패스 상향식(Bottom-up) 순회로 고속 측정하고, 정밀 바이트 정렬·깊이 제한·필터링·JSON 출력을 제공하는 크로스 플랫폼 디스크 사용량 분석 도구입니다.

---

## ✨ 주요 특징

- **단일 패스(`os.scandir`) 상향식(Bottom-up) 집계**:
  - 외부 프로세스(`find`, `xargs`, `du`, `sort`) 포크 없이 Python 3.8+ 표준 라이브러리만으로 트리 전체를 1회 순회하며 용량을 합산합니다.
  - `--recursive` 및 `--max-depth` 사용 시에도 중복 디스크 I/O 없이 빠른 성능을 제공합니다.
- **정밀 바이트 단위 정렬**:
  - 반올림된 문자열이 아닌 실제 바이트(`int`) 기준으로 오름차순/내림차순 정렬하고, 동점 시 경로명 오름차순으로 일관된 결과를 보장합니다.
- **유연한 필터링 및 출력 제어**:
  - `--top`, `--min-size`, `--type`, `--exclude`, `--max-depth`, `--one-file-system`, `--apparent-size` 등 실무 분석 옵션을 지원합니다.
  - `--bytes`, `--unit`, `--total`, `--json`을 통해 사람이 읽기 쉬운 출력과 스크립트/모니터링 자동화 연계를 모두 지원합니다.
- **안전한 예외 처리 및 실시간 진행 시각화**:
  - 권한 부족(`PermissionError`) 경로를 만나도 중단되지 않고 안전하게 건너뛰며, 대화형 터미널(`stderr` TTY)에서는 실시간 회전 스피너와 함께 현재 탐색 중인 경로를 표시합니다.
- **자동 페이징 (`PAGER` / `less`) 및 `--no-pager`**:
  - 출력 결과가 현재 터미널 영역을 초과하면 자동으로 페이저(`PAGER` → `less -R -X` → `more`)를 통해 탐색할 수 있으며, 하단 안내에 따라 `q`를 눌러 종료한 뒤에도 보던 출력 내용이 화면에 그대로 유지됩니다. 전체 결과를 한 번에 출력하려면 `--no-pager` 옵션을 사용합니다. (파이프/리다이렉션 시 자동 비활성화)
- **지능형 Bash 자동완성**:
  - Long Option 및 `--type`, `--unit` 인자 값과 경로 자동완성을 지원합니다.

---

## ⚙️ 파라미터 명세

| 파라미터 | 필수 여부 | 기본값 | 설명 |
| :--- | :---: | :---: | :--- |
| `[directory ...]` | 선택 | `.` (현재 디렉토리) | 탐색 대상 디렉토리 또는 파일 경로 (다중 지정 가능) |
| `--sort-asc` | 선택 | - | 크기 기준 오름차순(Ascending) 정렬 (`--sort-desc`와 상호 배타) |
| `--sort-desc` | 선택 | - | 크기 기준 내림차순(Descending) 정렬 (`--sort-asc`와 상호 배타) |
| `--recursive` | 선택 | 비활성 | 하위 디렉토리 및 파일 전체 재귀 탐색 |
| `--max-depth <N>` | 선택 | 미지정 (직하위 1단계) | 출력 최대 깊이 제한 (`0` 이상 정수) |
| `--top <N>` | 선택 | - | 정렬/필터링된 결과 중 상위 `N`개만 출력 |
| `--min-size <SIZE>` | 선택 | - | 최소 크기 필터 (예: `100K`, `50M`, `1.5G`, `1024`) |
| `--type <all\|dir\|file>` | 선택 | `all` | 출력 대상 유형 필터 |
| `--exclude <PATTERN>` | 선택 | - | 제외할 glob 패턴 (다중 지정 가능, 예: `--exclude .git`) |
| `--total` | 선택 | 비활성 | 전체 합계 용량 및 표시 항목 수 요약 출력 |
| `--apparent-size` | 선택 | 비활성 | 디스크 할당 블록 대신 논리적 파일 크기(`st_size`) 기준 계산 |
| `--one-file-system` | 선택 | 비활성 | 시작 경로와 동일한 파일시스템(`st_dev`) 내부만 탐색 |
| `--bytes` | 선택 | 비활성 | 크기를 바이트(`Byte`) 단위 정수로 출력 (`--unit`과 상호 배타) |
| `--unit <auto\|B\|K\|M\|G\|T>` | 선택 | `auto` | 출력 단위 고정 지정 |
| `--json` | 선택 | 비활성 | 결과를 JSON 형식으로 출력 |
| `--no-pager` | 선택 | 비활성 | 출력 결과가 터미널을 초과해도 페이저를 사용하지 않고 한 번에 출력 |
| `--verbose` | 선택 | 비활성 | 접근 불가 경로 등 상세 진단 로그를 `stderr`로 출력 |
| `--version` | 선택 | - | 스크립트 버전 정보 출력 후 종료 |
| `--help` | 선택 | - | 도움말 메시지를 표시하고 종료 |

---

## 🚀 사용 예시

### 1. 현재 디렉토리 직하위 항목 크기 내림차순 정렬 및 합계 표시
```bash
disk-size --sort-desc --total .
```

### 2. 대용량 디렉토리에서 상위 20개 항목 추출 (`.git`, `node_modules` 제외)
```bash
disk-size --recursive --sort-desc --top 20 --exclude .git --exclude node_modules /var/log
```

### 3. 깊이 2단계까지 `100M` 이상 디렉토리만 JSON 형식으로 조회
```bash
disk-size --max-depth 2 --type dir --min-size 100M --sort-desc --json --total /data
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
sciectl install --tool sys/disk-size --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool sys/disk-size --target global
```

### 3. 실행 요구사항
- **Python 3.8 이상** (표준 라이브러리만 사용하며 별도 패키지 설치가 필요 없습니다.)
