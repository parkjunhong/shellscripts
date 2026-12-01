# 🔎 grep-files

지정된 디렉토리(복수 지원)에서 파일들을 대상으로 특정 문자열(`--pattern`)이 **포함된 파일(`match`)** 또는 **누락된 파일(`missing`)**을 스캔하여 **디렉토리·서브디렉토리별 건수 통계 및 매칭 줄 번호·내용(`grep -rn` 형식) 리포트**를 생성하는 CLI 도구입니다.

---

## ✨ 주요 특징

1. **확장자(`--ext`) 선택화 및 다중 확장자 지원**
   * `--ext`를 생략하면 확장자에 구애받지 않고 **모든 텍스트 파일**을 대상으로 검색합니다 (`.git` 디렉토리 및 바이너리 파일 자동 제외).
   * `--ext sh,completion,properties`처럼 콤마(`,`)로 구분하거나 `--ext`를 여러 번 지정하여 복수 확장자를 한 번에 검색할 수 있습니다.
2. **파일 목록 전용 모드(`--files-only`) 및 고속 스캔**
   * 매칭된 줄 번호 및 상세 내용 출력을 생략하고 조건에 부합하는 **파일 목록만 빠르게 확인**할 수 있습니다.
   * `match` 모드에서 `--files-only` 사용 시 첫 번째 일치 항목 발견 즉시 파일 검사를 완료(`grep -q`)하여 대용량 파일 및 대규모 디렉토리 탐색 성능을 대폭 최적화합니다.
3. **검사 모수(Scanned Count) 및 매칭 통계 동시 제공**
   * 전체 검사 대상 파일 수(`total_scanned`) 대비 매칭된 파일 수(`total_count`)를 디렉토리별로 함께 출력하여 검색 범위를 명확히 파악할 수 있습니다.
4. **`grep -rn` 스타일 줄 번호 및 매칭 내용 출력 (`match` 모드 기본)**
   * `📋 검색된 파일 목록 및 매칭 내용` 섹션에서 각 파일 경로 하단에 매칭된 줄 번호(`[L줄번호]`)와 해당 줄의 내용을 함께 출력합니다.
5. **안전한 배열 기반 실행 (`eval` 제거)**
   * 공백이나 특수문자가 포함된 경로에서도 단어 분리(Word Splitting) 없이 안전하게 동작합니다.

---

## ⚙️ 파라미터 명세

| 옵션 | 필수 여부 | 기본값 | 복수 지정 | 설명 |
| :--- | :---: | :---: | :---: | :--- |
| `--pattern <STRING>` | **필수** | - | 불가 | 파일 내부에서 찾을 문자열 |
| `--ext <EXT1[,EXT2...]>` | 선택 | 전체 텍스트 파일(`*`) | **가능** | 검색할 파일 확장자 (콤마 구분 가능, 대소문자 무시) |
| `--dir <DIR>` | 선택 | 현재 디렉토리(`$PWD`) | **가능** | 검색 대상 디렉토리 경로 |
| `--exclude-dir <DIR>` | 선택 | `.git` 기본 제외 | **가능** | 검색에서 제외할 디렉토리 경로 또는 폴더명 |
| `--mode <match\|missing>` | 선택 | `match` | 불가 | `match`(문자열 포함 파일) 또는 `missing`(문자열 누락 파일) |
| `--files-only` | 선택 | `false` | 불가 | 매칭된 줄 번호 및 내용 출력을 생략하고 파일 목록만 출력 |
| `--ignore-case` | 선택 | `false` | 불가 | 찾을 문자열(`--pattern`)의 대소문자 무시 |
| `--output <FILE>` | 선택 | 화면 출력 | 불가 | 결과 리포트를 지정한 파일로 저장 |
| `--help` | 선택 | - | 불가 | 도움말 출력 |

---

## 🚀 사용 예시

### 1. 확장자 제한 없이 모든 텍스트 파일에서 문자열 검색 (줄 번호 및 내용 포함)
```bash
./grep-files --pattern searching-word --dir ../../
```

### 2. 복수 확장자(`sh,completion,properties`)를 지정하여 검색
```bash
./grep-files --ext sh,completion,properties --pattern searching-word --dir ../../
```

### 3. 세부 줄 정보 없이 일치하는 파일 목록만 빠르게 확인
```bash
./grep-files --pattern searching-word --dir ../../ --files-only
```

### 4. 특정 어노테이션(`@NullMarked`)이 누락된(`.java`) 파일 감사 리포트 출력
```bash
./grep-files --dir /path/to/project/src --ext java --pattern "@NullMarked" --mode missing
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

`sciectl` 도구를 사용하여 개인 실행 경로(`~/.local/bin`) 또는 시스템 전역 경로에 간편하게 설치할 수 있습니다. 설치 시 Bash 자동완성 스크립트와 `man` 매뉴얼 페이지도 시스템 표준 경로에 자동으로 등록됩니다.

```bash
# 개인 환경 설치 (~/.local/bin, 사용자 자동완성 등록)
sciectl install --tool utils/grep-files --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool utils/grep-files --target global
```
