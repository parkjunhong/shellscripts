# uuid-list

시스템의 `uuidgen` 유틸리티를 기반으로 지정한 개수만큼 고유 UUID(Universally Unique Identifier)를 연속 생성하여 표준 출력으로 반환하는 경량 생성 도구입니다.

---

## ✨ 주요 특징

- **대량 고유 UUID 일괄 생성**: 테스트 데이터 생성, 분산 시스템 키 생성 등에 필요한 고유 식별자(UUID)를 원하는 수량만큼 빠르게 생성합니다.
- **기본값 지원**: 개수 인자를 생략할 경우 기본 1개의 UUID를 생성합니다.
- **입력 유효성 검증**: 숫자가 아닌 잘못된 인자가 전달될 경우 즉시 오류를 감지하고 도움말을 표시합니다.
- **지능형 Bash 자동완성**: 자주 사용하는 생성 단위(1, 5, 10, 20, 50, 100 등)를 추천합니다.

---

## ⚙️ 파라미터 명세

| 파라미터 | 필수 여부 | 기본값 | 설명 |
| :--- | :---: | :---: | :--- |
| `<count>` | 선택 | `1` | 생성할 UUID의 개수 (양의 정수) |
| `--help` | 선택 | - | 도움말 메시지를 표시합니다. |

---

## 🚀 사용 예시

### 1. 단일 UUID 생성 (기본값)
```bash
uuid-list
```

### 2. 5개의 UUID 연속 생성
```bash
uuid-list 5
```

### 3. 생성된 UUID 목록을 파일로 저장
```bash
uuid-list 100 > ./uuids.txt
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
sciectl install --tool utils/uuid-list --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool utils/uuid-list --target global
```
