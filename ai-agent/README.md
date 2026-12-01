# AI-Agent Customization Shell Scripts

AI 에이전트(Antigravity, Claude Code, Cursor 등)에서 활용하는 스킬(`skill`) 및 규칙(`rule`) 디렉토리를 카테고리별로 생성·삭제하고, 외부 스킬/규칙을 심볼릭 링크로 참조 및 조회하는 표준 CLI 관리 도구 모음입니다.

모든 도구는 독립 실행형 Canonical 디렉토리 구조(`ai-agent/<tool>/<tool>`), 리눅스 표준 Bash 자동완성(`.completion`), 그리고 상세한 개별 `README.md`를 갖추고 있습니다.

---

## 🛠️ 제공 도구 목록

| 도구명 | Canonical 경로 | 주요 기능 및 특징 | Bash 자동완성 | 개별 문서 |
| :--- | :--- | :--- | :---: | :---: |
| **asr-cli** | [`asr-cli/`](asr-cli/asr-cli) | AI-Agent 스킬(`SKILL.md`) 및 규칙(`${NAME}.md`) 생성(`create`), 삭제(`remove`), 심볼릭 링크 참조 추가(`add`), 목록 조회(`list`) | ✅ 지원 | [상세보기](asr-cli/README.md) |

---

## 📂 디렉토리 구조

```text
ai-agent/
├── README.md                           # AI-Agent 도구 종합 안내 (본 문서)
└── asr-cli/
    ├── asr-cli                         # AI-Agent Customization System CLI 도구
    ├── asr-cli.completion              # Bash 자동완성 스크립트
    ├── PURPOSE.md                      # asr-cli 도입 목적 및 독립 공간 관리 권고문
    └── README.md                       # 개별 도구 상세 설명서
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

`sciectl` 도구를 사용하여 원격 저장소 `clone` 없이 카탈로그 일괄 설치 또는 개별 도구 설치를 수행할 수 있습니다. 설치 시 Bash 자동완성 스크립트도 시스템 표준 경로에 자동으로 등록됩니다.

```bash
# 1. 카탈로그 일괄 설치 (개인 환경 ~/.local/bin)
sciectl install --catalog ai-agent --target local

# 2. 개별 도구 설치 (개인 환경 ~/.local/bin, 사용자 자동완성 등록)
sciectl install --tool ai-agent/asr-cli --target local

# 3. 개별 도구 설치 (시스템 전역 /usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool ai-agent/asr-cli --target global
```
