# 🎯 `asr-cli` 도입 목적 및 사용 권고 (Purpose & Recommendation)

> **"개발 프로젝트 공간은 순수하게 코드와 비즈니스 로직을 위해 남겨두고, 다중 AI-Agent(`Antigravity`, `Claude Code`, `OpenAI Codex`)를 위한 지식 자산(`Skill` / `Rule`)은 각각 독립된 원격 저장소 단위로 관리하십시오."**

`asr-cli`(**AI-Agent Customization System CLI**)는 다양한 AI 코딩 에이전트가 사용하는 **스킬(`Skill`)**과 **독립 규칙(`Rule`)**을 개별 개발 프로젝트 디렉토리 내부가 아닌 **중앙 독립 저장공간(`${AI_AGENT_CUSTOMIZATION_HOME}` 직하위 `<agy|claude|codex>-<skill|rule>-<category>`)**에서 생성·관리·편집·복사·조회할 수 있도록 지원하는 통합 CLI 도구입니다.

---

## 1. 배경: 왜 독립 평탄화(Flat) 저장공간 구조가 필요한가?

1. **개발 프로젝트 저장소(Git) 오염 방지**: 애플리케이션 코드와 개인/팀 AI 에이전트 프롬프트 및 보조 스크립트를 완전히 분리합니다.
2. **원격 저장소(SRP Hub) 단위 독립 관리**: 카테고리별 스킬 묶음(`agy-skill-bash`)과 독립 규칙(`agy-rule-bash`, `claude-rule-java`, `codex-rule-java`)을 각각 **독립적인 Git 저장소**로 분리하여 버전 관리·배포·공유할 수 있습니다.
3. **에이전트 간 규격 불일치 최소화**:
   - 스킬 경로는 3개 에이전트 모두 `.agents/skills/<name>/SKILL.md`로 통일합니다.
   - 규칙 파일명은 각 에이전트의 공식 루트 규칙 파일명(`antigravity`/`codex` → `AGENTS.md`, `claude` → `CLAUDE.md`)에 맞춰 자동 생성합니다.
4. **심볼릭 링크 의존 제거**: 각 디렉토리를 원격 저장소로 푸시할 때 로컬 절대 경로 심볼릭 링크가 깨지지 않도록 독립 복사(`add`) 방식을 사용합니다.

---

## 2. `asr-cli` 아키텍처 개요

```mermaid
flowchart LR
  subgraph DEV["💻 개발 프로젝트 공간 (순수 코드 유지)"]
    P1["Project A (ERP Server)"]
    P2["Project B (Shell Scripts)"]
  end

  subgraph ASR["🏠 중앙 독립 저장공간 ($AI_AGENT_CUSTOMIZATION_HOME)"]
    direction TB
    AGY_S["agy-skill-bash/.agents/skills/..."]
    AGY_R["agy-rule-java/AGENTS.md"]
    CLAUDE_S["claude-skill-java/.agents/skills/..."]
    CLAUDE_R["claude-rule-java/CLAUDE.md"]
    CODEX_S["codex-skill-backend/.agents/skills/..."]
    CODEX_R["codex-rule-arch/AGENTS.md"]
  end

  subgraph EXT["🌐 외부 독립 자산 (선택)"]
    E1["외부 스킬 디렉토리 (--skill-dir)"]
    E2["외부 규칙 파일/디렉토리 (--rule-file / --rule-dir)"]
  end

  AGENT(("🤖 AI Agents\n(Antigravity / Claude / Codex)"))

  P1 & P2 --- AGENT
  AGY_S & AGY_R & CLAUDE_S & CLAUDE_R & CODEX_S & CODEX_R -. "필요한 독립 저장공간만 마운트" .-> AGENT
  E1 & E2 -. "독립 복사 (.git 제외, add)" .-> ASR
```

---

## 3. 기존 방식 vs `asr-cli` 독립 저장공간 방식 비교

| 비교 항목 | 프로젝트 내 직접 관리 방식 | 구 계층형 구조 (`<agent>/<kind>/<cat>`) | `asr-cli` 평탄화 독립 저장공간 방식 (현재) |
| :--- | :--- | :--- | :--- |
| **저장 위치** | `<project>/.agents/` | `${HOME}/{antigravity,claude,codex}/{skills,rules}/...` | **`${HOME}/<agy\|claude\|codex>-<skill\|rule>-<category>`** |
| **원격 저장소 단위** | 코드 저장소에 혼재 | 상위 에이전트 폴더에 종속 | **카테고리별 스킬/규칙 각각 독립 Git 저장소화 가능** |
| **규칙 파일 구조** | 도구별 상이 | 하위 폴더 및 Frontmatter 혼재 | **1 저장공간 = 1 루트 규칙 (`AGENTS.md` / `CLAUDE.md`)** |
| **스킬 경로 규격** | 도구별 상이 | `.agents/skills` / `.claude/skills` 혼재 | **3개 에이전트 공통 `.agents/skills/<name>/SKILL.md`** |
| **재사용 방식 (`add`)** | 수동 복사 | 심볼릭 링크 (`ln -s`, 원격 푸시 시 깨짐) | **독립 복사 (`cp`, `.git` 제외 및 내부 링크 역참조)** |
| **저장소 안전성** | 없음 | 마지막 항목 삭제 시 폴더 삭제 | **`.git` 등 메타 파일 감지 시 카테고리 자동 삭제 차단** |

---

## 4. 권장 운영 가이드

```bash
export AI_AGENT_CUSTOMIZATION_HOME="$HOME/dev/ai-agents-srp-hub"

# 1) 독립 스킬/규칙 저장공간 생성
asr-cli --agent agy    create skill --category bash --name bash-scripts
asr-cli --agent agy    create rule  --category java
asr-cli --agent claude create rule  --category java
asr-cli --agent codex  create rule  --category java

# 2) 외부/내부 자원을 독립 복사본으로 편입 (.git 제외)
asr-cli --agent agy    add skill --category devops --skill-dir ~/ext-skills/docker-builder
asr-cli --agent claude add rule  --category team   --rule-dir  ~/ext-rules/java-guide

# 3) 편집 및 통합 조회
asr-cli --agent agy    edit skill --file bash-scripts
asr-cli --agent claude edit rule  --category java
asr-cli list
```

작업 중인 개발 프로젝트와 함께 필요한 독립 저장공간(`${AI_AGENT_CUSTOMIZATION_HOME}/<prefix>-<skill|rule>-<category>`)을 에이전트 워크스페이스에 마운트하거나, 각 디렉토리 내부에서 독립적으로 `git init` / 원격 저장소 푸시를 수행하여 깔끔하게 운영할 수 있습니다.
