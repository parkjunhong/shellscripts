# 🚀 install-maven

Apache Maven 공식 저장소(Maven Central / Apache CDN / Apache Archive)에서 사용 가능한 **Maven 3.x / 4.x** 버전 목록을 동적으로 조회하고, 사용자가 선택한 버전의 바이너리 배포판(`.tar.gz`)을 SHA-512 무결성 검증 후 지정된 디렉토리(기본값: `/opt`)에 설치하는 CLI 도구입니다.

---

## ✨ 주요 특징

1. **공식 저장소 다중 폴백 조회**
   * **1차**: Maven Central `maven-metadata.xml`을 통해 3.x 이상 전체 버전 목록을 고속으로 조회합니다.
   * **2차/3차 폴백**: 네트워크 환경에 따라 Apache CDN(`dlcdn.apache.org`) 및 Apache Archive(`archive.apache.org`) 디렉토리 목록을 순차적으로 폴백 조회합니다.
2. **설치 버전 자동 감지 및 합리적 버전 목록 필터링**
   * 설치 대상 디렉토리(`/opt/apache-maven-*`) 및 현재 `mvn --version`을 스캔하여 설치된 버전을 자동 감지합니다.
   * 목록에 `(latest)`, `(installed)`, `(latest, installed)` 라벨을 표시하고, 생략된 구간은 `... (<N>개 버전 생략)`으로 안내합니다.
3. **유연한 필터링 및 프리릴리스 지원**
   * `--version`, `--version-matched`, `--unlimited` 옵션으로 원하는 버전군을 빠르게 찾을 수 있습니다.
   * 기본 목록에는 정식 릴리스만 표시하며, `--pre-release` 옵션을 통해 `alpha`, `beta`, `rc` 버전도 조회·설치할 수 있습니다.
4. **SHA-512 체크섬 및 아카이브 무결성 검증**
   * 다운로드한 아카이브의 SHA-512 체크섬을 원격 `.sha512` 파일과 대조하고 `tar -tzf`로 압축 무결성을 검증한 뒤 압축을 해제합니다.
5. **시뮬레이션 모드 (`--dry-run`) 지원**
   * 실제 다운로드 및 시스템 디렉토리 변경 없이 실행될 명령과 대상 경로를 사전 확인할 수 있습니다.

---

## ⚙️ 파라미터 명세

| 옵션 | 필수 여부 | 설명 |
| :--- | :---: | :--- |
| `--version <버전>` | 선택 | 원격 저장소에서 검색/기준으로 사용할 버전 식별자 (예: `3`, `3.9`, `3.9.15`, `4.0.0-rc-7`) |
| `--version-matched` | 선택 | `--version` 값과 접두사 일치(`startsWith`)하는 버전군만 필터링 (`--version`과 함께 사용) |
| `--pre-release` | 선택 | `alpha`, `beta`, `rc` 등 프리릴리스 버전도 목록에 포함 |
| `--unlimited` | 선택 | 구간별 최대 5개 목록 제한을 해제하고 조건에 맞는 전체 버전 목록 출력 |
| `--install-dir <경로>` | 선택 | Maven 아카이브를 압축 해제할 상위 디렉토리 (기본값: `/opt`) |
| `--dry-run` | 선택 | 실제 다운로드 및 설치를 수행하지 않고 실행 계획만 출력 |
| `--help` | 선택 | 도움말 출력 및 종료 |

> **주의**: 단축 옵션(`-v`, `-d`, `-h` 등)은 지원하지 않으며 Long 옵션만 지원합니다.

---

## 🚀 사용 예시

```bash
# 1) 설치 상태에 따른 최신 버전 목록 대화형 확인 및 선택 설치
install-maven

# 2) 특정 버전군(예: 3.9.*)만 필터링하여 조회
install-maven --version 3.9 --version-matched

# 3) Maven 4 프리릴리스(RC 등) 포함 전체 목록 조회
install-maven --pre-release --unlimited

# 4) 사용자 홈 디렉토리 하위 등 지정 경로에 설치
install-maven --install-dir "$HOME/tools"

# 5) 실제 설치 없이 시뮬레이션 모드로 확인
install-maven --version 3.9.15 --dry-run
```

---

## 🛠️ 설치 안내

```bash
# 개인 환경 (~/.local/bin, 사용자 자동완성 등록)
sciectl install --tool installer/install-maven --target local

# 시스템 전역 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool installer/install-maven --target global
```
