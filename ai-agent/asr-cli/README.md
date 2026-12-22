# 🛠️ asr-cli

AI-Agent Customization System에서 사용하는 **다중 AI 에이전트(`antigravity`/`agy`, `claude`, `codex`)** 전용 **스킬(`skill`)**과 **독립 규칙(`rule`)** 저장공간을 **생성(`create`)**, **삭제(`remove`)**, **독립 복사 추가(`add`)**, **편집(`edit`)**, **트리 구조 조회(`list`)**하는 통합 관리 CLI 도구입니다.

> 💡 **도입 배경 및 사용 권고**: 왜 개발 프로젝트 내부가 아닌 독립된 저장공간에서 스킬과 규칙을 관리해야 하는지에 대한 상세 내용은 [**`PURPOSE.md` (도입 목적 및 사용 권고)**](./PURPOSE.md) 문서를 참조하세요.

---

## ✨ 주요 특징

1. **에이전트 접두사 기반 평탄화(Flat) 독립 저장공간 구조**
   * 에이전트별 상위 루트 디렉토리(`antigravity/`, `claude/`, `codex/`)를 두지 않고, 환경변수 `AI_AGENT_CUSTOMIZATION_HOME`(또는 `--home <경로>`) **직하위에 독립 저장공간 디렉토리**를 생성합니다.
   * 각 디렉토리는 개별 원격 Git 저장소로 푸시될 독립 단위이며, CLI `--category` 입력 및 자동완성 추천 시에는 접두사가 제외된 논리 카테고리 이름을 사용합니다.
   * **에이전트별 생성 경로 규격**:
     * **`antigravity` (`agy`)**:
       * Skill: `${AI_AGENT_CUSTOMIZATION_HOME}/agy-skill-${CATEGORY}/.agents/skills/${NAME}/{SKILL.md,scripts/,templates/,references/}`
       * Rule : `${AI_AGENT_CUSTOMIZATION_HOME}/agy-rule-${CATEGORY}/{AGENTS.md,scripts/,templates/,references/}`
     * **`claude` (Claude Code)**:
       * Skill: `${AI_AGENT_CUSTOMIZATION_HOME}/claude-skill-${CATEGORY}/.agents/skills/${NAME}/{SKILL.md,references/,scripts/,assets/}`
       * Rule : `${AI_AGENT_CUSTOMIZATION_HOME}/claude-rule-${CATEGORY}/{CLAUDE.md,references/,scripts/,assets/}`
     * **`codex` (OpenAI Codex)**:
       * Skill: `${AI_AGENT_CUSTOMIZATION_HOME}/codex-skill-${CATEGORY}/.agents/skills/${NAME}/{SKILL.md,agents/openai.yaml,references/,scripts/,assets/}`
       * Rule : `${AI_AGENT_CUSTOMIZATION_HOME}/codex-rule-${CATEGORY}/{AGENTS.md,references/,scripts/,assets/}`
   * **명령어별 `--agent` 동작**:
     * `create` / `remove` / `add` / `edit`: **`--agent` 필수 지정** (`agy`는 `antigravity`의 약어)
     * `list`: `--agent` 생략 시 존재하는 모든 에이전트 접두사(`agy-`, `claude-`, `codex-`)의 `skill`/`rule` 정보를 통합 조회

2. **`rule` CLI `--category` 단일화 및 에이전트별 공식 루트 규칙 파일명 적용**
   * 1개의 규칙 저장공간 디렉토리 = 1개의 독립 규칙 파일 구조이므로 `create rule`, `remove rule`, `edit rule`, `list rule`에서는 **`--category`만 사용**합니다. (`--name` 옵션은 `skill` 전용)
   * 3개 에이전트 모두 루트 규칙 파일 표준에 따라 **YAML Frontmatter 없는 순수 Markdown** 문서로 생성합니다.
     * `antigravity` (`agy`): `AGENTS.md`
     * `claude`: `CLAUDE.md`
     * `codex`: `AGENTS.md`

3. **에이전트별 맞춤형 초기 템플릿 및 전역 스킬 이름 중복 차단 (`create`)**
   * **`skill` (`SKILL.md`)**: 3개 에이전트 모두 `.agents/skills/${NAME}/SKILL.md`로 통일하되, 에이전트별 Frontmatter·섹션 템플릿 및 보조 디렉토리(`agy`: `scripts/templates/references`, `claude`: `references/scripts/assets`, `codex`: `agents/openai.yaml`, `references/scripts/assets`)를 맞춤 생성합니다.
   * **전역 중복 검사**: `create skill` / `add skill` 시 동일 에이전트의 모든 `<prefix>-skill-*` 저장공간을 전수 검사해 디렉토리명 또는 `SKILL.md` Frontmatter `name:` 속성이 중복되면 차단합니다.

4. **원격 저장소 독립성을 보장하는 복사 방식 (`add`)**
   * 기존 심볼릭 링크(`ln -s`) 대신 **독립 복사(`cp`, `.git` 제외, 내부 심볼릭 링크 역참조)** 방식을 사용하여 각 디렉토리를 원격 Git 저장소에 푸시해도 참조가 깨지지 않습니다.
   * `--force`로 기존 규칙 저장소를 교체할 때도 대상 디렉토리의 기존 **`.git` 메타데이터는 보존**됩니다.
   * `add rule`에서 외부 디렉토리(`--rule-dir`) 또는 내부 규칙(`--name`)의 파일명이 대상 에이전트 표준(`AGENTS.md` ↔ `CLAUDE.md`)과 다르면 자동으로 정규화합니다.

5. **독립 저장소 보호 안전장치 포함 삭제 (`remove`)**
   * `remove skill --category <cat> --name <last-skill>`로 마지막 스킬을 삭제한 뒤에도, 해당 카테고리에 `.git`, `README.md`, `LICENSE`, `plugin.json` 등 저장소 메타 파일이 존재하면 **카테고리 디렉토리를 자동 삭제하지 않고 보존**합니다.
   * `--category`에 콤마(`,`) 다중 지정을 지원하며, 삭제 전 1회 `[y/n]` 확인을 요청합니다 (`--force` 지정 시 즉시 삭제). `.git` 포함 디렉토리 삭제 시 경고 문구를 함께 출력합니다.

6. **`vim` 기반 스킬/규칙 편집 및 미설치 시 자동 설치 (`edit`)**
   * `skill`: `--file <스킬명>`만으로 전체 `<prefix>-skill-*` 저장공간을 탐색해 편집하거나 `--category <CAT> --name <NAME>`으로 지정할 수 있습니다.
   * `rule`: `--category <CAT>`(또는 `--file <CAT|파일경로>`)로 `AGENTS.md` / `CLAUDE.md`를 즉시 편집합니다.
   * 심볼릭 링크인 경우 실제 원본 경로(Canonical Path)를 해석해 링크 깨짐을 방지합니다.

7. **순수 Bash 기반 `tree` 스타일 계층 조회 (`list`)**
   * `*-plugin-*`, `.github` 등 비대상 디렉토리와 `.git` 내부 메타데이터, 빈 디렉토리를 자동으로 제외합니다.
   * 상대 경로(`./agy-skill-bash`, `./claude-rule-java`)와 미니멀 태그(`[🚀]`, `[📜]`)로 깔끔하게 출력합니다.

8. **단계별 Bash 자동완성 (`asr-cli.completion`)**
   * `<prefix>-skill-*` / `<prefix>-rule-*` 패턴만 정확히 탐색하며, `rule` 명령어에서는 `--name` 후보를 노출하지 않습니다.
   * `add rule`에서는 `--name`, `--rule-file`, `--rule-dir`을 모든 에이전트에서 상호 배타적으로 제안합니다.

---

## ⚙️ 파라미터 명세

### 공통 옵션
| 파라미터 | 필수 여부 | 기본값 | 설명 |
| :--- | :---: | :---: | :--- |
| `--agent <antigravity\|agy\|claude\|codex>` | **명령어별 상이** | `create`/`remove`/`add`/`edit`: **필수**<br>`list`: 선택 (생략 시 전체) | 대상 AI Agent 지정 (`agy`는 `antigravity`의 약어) |
| `--home <경로>` | 선택 | `$AI_AGENT_CUSTOMIZATION_HOME` | 커스터마이징 루트 디렉토리 경로 직접 지정 |
| `--help` | 선택 | - | 전체 도움말 또는 서브커맨드별 도움말 출력 |

### 1. `create`
| 명령어 | 필수 옵션 | 선택 옵션 |
| :--- | :--- | :--- |
| `asr-cli --agent <AGENT> create skill` | `--category <CAT>`, `--name <NAME>` | `--home <DIR>`, `--force`, `--help` |
| `asr-cli --agent <AGENT> create rule` | `--category <CAT>` (`--name` 사용 불가) | `--home <DIR>`, `--force`, `--help` |

### 2. `remove`
| 명령어 | 필수 옵션 | 선택 옵션 |
| :--- | :--- | :--- |
| `asr-cli --agent <AGENT> remove skill` | `--category <CAT[,CAT2,...]>` | `--name <N1[,N2,...]>`, `--force`, `--home <DIR>`, `--help` |
| `asr-cli --agent <AGENT> remove rule` | `--category <CAT[,CAT2,...]>` (`--name` 사용 불가) | `--force`, `--home <DIR>`, `--help` |

### 3. `add` (독립 복사, `.git` 제외)
| 명령어 | 필수 옵션 | 선택 옵션 |
| :--- | :--- | :--- |
| `asr-cli --agent <AGENT> add skill` | `--category <CAT>`, (`--name <CAT/NAME\|DIR>` \| `--skill-dir <DIR>`) | `--force`, `--home <DIR>`, `--help` |
| `asr-cli --agent <AGENT> add rule` | `--category <CAT>`, (`--name <SRC_CAT\|DIR>` \| `--rule-file <FILE>` \| `--rule-dir <DIR>`) | `--force`, `--home <DIR>`, `--help` |

### 4. `edit`
| 명령어 | 필수 옵션 | 선택 옵션 |
| :--- | :--- | :--- |
| `asr-cli --agent <AGENT> edit skill` | (`--file <스킬명\|경로>` \| `--category <CAT> --name <NAME>`) | `--home <DIR>`, `--help` |
| `asr-cli --agent <AGENT> edit rule` | (`--category <CAT>` \| `--file <CAT\|경로>`) (`--name` 사용 불가) | `--home <DIR>`, `--help` |

### 5. `list`
| 명령어 | 필수 옵션 | 선택 옵션 |
| :--- | :--- | :--- |
| `asr-cli list [skill\|rule]` | 없음 | `--agent <AGENT>`, `--category <CAT[,CAT2,...]>`, `--name <N1[,N2,...]>` (`skill` 전용), `--home <DIR>`, `--help` |

---

## 🚀 사용 예시

### 1. 에이전트별 스킬 및 독립 규칙 생성 (`create`)
```bash
export AI_AGENT_CUSTOMIZATION_HOME="$HOME/dev/ai-agents-srp-hub"

# 1) Antigravity (agy-skill-bash, agy-rule-java/AGENTS.md)
asr-cli --agent agy create skill --category bash --name bash-scripts
asr-cli --agent agy create rule  --category java

# 2) Claude Code (claude-skill-java, claude-rule-java/CLAUDE.md)
asr-cli --agent claude create skill --category java --name java-code-review
asr-cli --agent claude create rule  --category java

# 3) OpenAI Codex (codex-skill-java, codex-rule-java/AGENTS.md)
asr-cli --agent codex create skill --category java --name java-code-review
asr-cli --agent codex create rule  --category java
```

### 2. 내부/외부 스킬 및 규칙 독립 복사 추가 (`add`)
```bash
# 1) 내부 스킬 복사 (심볼릭 링크가 아닌 독립 사본 생성, .git 제외)
asr-cli --agent agy add skill --category devops --name bash/bash-scripts

# 2) 외부 스킬 디렉토리 복사 (--skill-dir)
asr-cli --agent agy add skill --category devops --skill-dir ~/my-external-skills/docker-builder

# 3) 외부 마크다운 규칙 파일 복사 (--rule-file -> claude-rule-team/CLAUDE.md)
asr-cli --agent claude add rule --category team --rule-file ~/shared-docs/commit-convention.md

# 4) 외부 규칙 디렉토리 복사 (--rule-dir, .git 제외 및 표준 파일명 정규화)
asr-cli --agent codex add rule --category team --rule-dir ~/shared-docs/codex-architecture-rules
```

### 3. 트리(`├──`, `└──`) 구조로 조회 (`list`)
```bash
# 전체 에이전트 통합 조회 (*-plugin-*, .github, .git 자동 제외)
asr-cli list

# 특정 에이전트만 조회
asr-cli --agent claude list

# 특정 카테고리/스킬 필터링 조회
asr-cli --agent agy list skill --category bash --name bash-scripts
asr-cli --agent claude list rule --category java
```

### 4. 편집 (`edit`) 및 삭제 (`remove`)
```bash
# 스킬 편집 (--file 단독 또는 --category --name)
asr-cli --agent agy edit skill --file bash-scripts
asr-cli --agent agy edit skill --category bash --name bash-scripts

# 규칙 편집 (--category 단독)
asr-cli --agent claude edit rule --category java

# 마지막 스킬 삭제 시 .git 등 저장소 메타 파일이 있으면 카테고리 디렉토리 자동 보존
asr-cli --agent agy remove skill --category bash --name bash-scripts

# 규칙 저장공간 삭제
asr-cli --agent codex remove rule --category java --force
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

`sciectl` 도구를 사용하여 개인 실행 경로(`~/.local/bin`) 또는 시스템 전역 경로에 설치할 수 있습니다. 설치 시 Bash 자동완성 스크립트와 `man` 매뉴얼 페이지도 시스템 표준 경로에 자동으로 등록됩니다.

```bash
# 개인 환경 설치 (~/.local/bin, 사용자 자동완성 등록)
sciectl install --tool ai-agent/asr-cli --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool ai-agent/asr-cli --target global
```
