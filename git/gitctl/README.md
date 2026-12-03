# 🛠️ gitctl

Git 브랜치·커밋·병합·동기화·PR/MR·태그·저장소 초기화 및 **다중 저장소 일괄 제어**를 하나의 일관된 안전 가드레일과 인터페이스로 통합 제공하는 Python 3(Stdlib-only) 기반 CLI 컨트롤러입니다.

---

## ✨ 주요 특징

1. **통합 코어 엔진 공유**
   * 원격 URL 파싱, GitHub(`gh`)/GitLab(`glab`) API 인증 및 PAT 폴백 캐시, `--dir` 다중 저장소 재귀 탐색, 스레드 기반 진행 스피너, `watch --color` 자동 감지를 모든 도메인에서 공유합니다.
2. **`git-*` 래퍼 생태계의 중심**
   * `git-branch`, `git-commit`, `git-ff-sync`, `git-mrq`, `git-tags` 등 기존 `git-*` 명령어는 내부적으로 `gitctl`의 해당 도메인을 호출하는 얇은 래퍼로 동작합니다.
3. **표준 Long Option 전용 & 무의존 실행**
   * 외부 패키지 없이 Python 3.8+ 표준 라이브러리만으로 동작하며, 단축 옵션(`-h` 등)을 배제한 정규 롱 옵션만 지원합니다.

---

## ⚙️ 도메인 명세

```bash
gitctl <도메인> [서브커맨드] [옵션...]
gitctl --version
gitctl --help
```

| 도메인 | 설명 | 대응 `git-*` 래퍼 |
| :--- | :--- | :--- |
| **`branch`** | 브랜치 조회·삭제(`delete`)·생성(`add`)·복제(`clone`)·검색(`find`) 및 보호/기본 브랜치 제어(`protect`, `default`) | `git-branch` |
| **`commit`** | 커밋+푸시(`push`), 취소(`cancel`), 언스테이징(`unstaged`), 롤백(`rollback`) | `git-commit` |
| **`sync`** | Fast-Forward 동기화(`ff`), 브랜치 최신화 복귀(`pull`), 디렉토리 동기화 푸시(`dir`) | `git-ff-sync`, `git-pull`, `git-push-after-sync` |
| **`merge`** | 소스 &rarr; 타겟 브랜치 Pull &rarr; Merge &rarr; Push &rarr; 복귀 자동화 | `git-merge` |
| **`mrq`** | GitHub PR / GitLab MR / Git Push Options 생성 | `git-mrq` |
| **`getpr`** | Sparse-Checkout 기반 특정 파일/디렉토리 고속 다운로드 | `git-getpr` |
| **`tag`** | 표준 명명 규칙 기반 다중 프로젝트 태그 생성 및 푸시 | `git-tags` |
| **`repo`** | 저장소 초기화(`init`), 설정(`config`), 일괄 수정(`modify`), 축약 로그(`log-abbr`) | `git-init`, `git-config`, `git-modify`, `git-log-abbr` |
| **`batch`** | 다중 저장소 일괄 `status`, `log`, `pull`, `push` | `git-status-all`, `git-log-all`, `git-pull-all`, `git-push-all` |

---

## 🚀 설치 안내

```bash
# 개인 환경 (~/.local/bin)
sciectl install --tool git/gitctl --target local

# 시스템 전역 (/usr/local/bin)
sciectl install --tool git/gitctl --target global
```

> **참고**: `git-branch`, `git-commit` 등 `git-*` 래퍼 도구를 `sciectl`로 설치하면 헤더의 `# @depends: git/gitctl` 선언을 통해 `gitctl`이 자동으로 선행 설치/업데이트됩니다.
