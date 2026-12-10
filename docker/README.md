# 🐳 Docker & Container Management Shell Scripts

리눅스 환경에서 Docker CE 엔진 자동 설치(`install-docker`), 컨테이너 맞춤형 컬럼 및 필터 조회(`dkcontls`), 서브넷 충돌 사전 검증 기반 브릿지 네트워크 제어(`dknetcli`), Rootful/Rootless Docker 컨테이너·이미지·브릿지 RX/TX 실시간 TUI 모니터링(`dockmon`), GitLab 공식 이미지 일괄 다운로드 및 오프라인 아카이빙(`pull-gitlab-images`), 그리고 Docker Compose 프로젝트 초기 스캐폴딩(`setup-docker-compose`) 및 Systemd OS 서비스 등록 자동화(`setup-compose-service`)를 지원하는 표준 CLI/TUI 컨테이너 관리 도구 모음입니다.

모든 도구는 독립 실행형 Canonical 디렉토리 구조(`docker/<tool>/<tool>`), 최신 표준 Bash 자동완성(`.completion`), 그리고 상세한 개별 `README.md`를 갖추고 있습니다.

---

## 🛠️ 제공 도구 목록

| 도구명 | Canonical 경로 | 주요 기능 및 특징 | Bash 자동완성 | 개별 문서 |
| :--- | :--- | :--- | :---: | :---: |
| **dkcontls** | [`dkcontls/`](dkcontls/dkcontls) | `docker container ls` 래퍼, 콤마 구분 다중 출력 컬럼(`--format`) 선택 및 15종 필터(`--filter`) 동적 자동완성 | ✅ 지원 | [상세보기](dkcontls/README.md) |
| **dknetcli** | [`dknetcli/`](dknetcli/dknetcli) | 커널 브릿지 바인딩 및 서브넷 대역 중첩(Overlap) 5단계 사전 검증 기반 Docker 브릿지 네트워크 생성·삭제·조회 | ✅ 지원 | [상세보기](dknetcli/README.md) |
| **dockmon** | [`dockmon/`](dockmon/dockmon) | Rootful/Rootless Docker 컨테이너·이미지·브릿지 네트워크 실시간 `RX/TX` 트래픽 감시 및 `htop` 스타일 컬럼 설정 지원 순수 Python 3 TUI 도구 | ✅ 지원 | [상세보기](dockmon/README.md) |
| **install-docker** | [`install-docker/`](install-docker/install-docker) | 리눅스 배포판(`apt`, `dnf`, `yum`) 자동 감지, 외부 PPA 장애 격리 및 `docker` 그룹 권한 구성 일괄 설치 | ✅ 지원 | [상세보기](install-docker/README.md) |
| **install-docker-dev-config** | [`install-docker-dev-config/`](install-docker-dev-config/install-docker-dev-config) | Spring/Maven 프로젝트의 Docker 및 Docker Compose 표준 배포 구성 리소스(`maven-deploy-config`) 다운로드 | ✅ 지원 | [상세보기](install-docker-dev-config/README.md) |
| **pull-gitlab-images** | [`pull-gitlab-images/`](pull-gitlab-images/pull-gitlab-images) | 다중 GitLab 버전 공식 이미지(`gitlab-ee`/`ce`) 일괄 다운로드(`pull`) 및 오프라인 배포용 `.tar` 아카이브 저장(`save`) | ✅ 지원 | [상세보기](pull-gitlab-images/README.md) |
| **setup-compose-service** | [`setup-compose-service/`](setup-compose-service/setup-compose-service) | Docker Compose 프로젝트의 Systemd 유닛(`.service`), 전용 제어 스크립트(`<service>-ctl.sh`) 및 자동완성 일괄 생성 | ✅ 지원 | [상세보기](setup-compose-service/README.md) |
| **setup-docker-compose** | [`setup-docker-compose/`](setup-docker-compose/setup-docker-compose) | 로그 로테이션 및 필수 환경변수 검증이 적용된 표준 `.env` 및 `docker-compose.yml` 디렉토리 스캐폴딩 | ✅ 지원 | [상세보기](setup-docker-compose/README.md) |

---

## 📂 디렉토리 구조

```text
docker/
├── README.md                                   # Docker 도구 종합 안내 (본 문서)
├── dkcontls/
│   ├── dkcontls                                # 컨테이너 다중 컬럼 선택 및 필터 조회 CLI 도구
│   ├── dkcontls.completion                     # Bash 자동완성 스크립트
│   └── README.md                               # 개별 도구 상세 설명서
├── dknetcli/
│   ├── dknetcli                                # 브릿지 네트워크 라이프사이클 및 서브넷 충돌 검증 도구
│   ├── dknetcli.completion                     # Bash 자동완성 스크립트
│   └── README.md                               # 개별 도구 상세 설명서
├── dockmon/
│   ├── dockmon                                 # Docker 컨테이너·이미지·브릿지 RX/TX 실시간 TUI 모니터링 도구
│   ├── dockmon.completion                      # Bash 자동완성 스크립트
│   ├── man/
│   │   ├── man1/dockmon.1                      # CLI/TUI 매뉴얼 페이지
│   │   └── man5/dockmon.conf.5                 # config.json 설정 포맷 매뉴얼 페이지
│   └── README.md                               # 개별 도구 상세 설명서
├── install-docker/
│   ├── install-docker                          # 다중 배포판 지원 Docker CE 및 플러그인 설치 도구
│   ├── install-docker.completion               # Bash 자동완성 스크립트
│   └── README.md                               # 개별 도구 상세 설명서
├── install-docker-dev-config/
│   ├── install-docker-dev-config               # Maven/Docker 표준 배포 환경 리소스 다운로드 도구
│   ├── install-docker-dev-config.completion    # Bash 자동완성 스크립트
│   └── README.md                               # 개별 도구 상세 설명서
├── pull-gitlab-images/
│   ├── pull-gitlab-images                      # GitLab 이미지 일괄 Pull 및 오프라인 tar 저장 도구
│   ├── pull-gitlab-images.completion           # Bash 자동완성 스크립트
│   └── README.md                               # 개별 도구 상세 설명서
├── setup-compose-service/
│   ├── setup-compose-service                   # Docker Compose 기반 Systemd 서비스 및 제어 스크립트 생성기
│   ├── setup-compose-service.completion        # Bash 자동완성 스크립트
│   └── README.md                               # 개별 도구 상세 설명서
└── setup-docker-compose/
    ├── setup-docker-compose                    # 표준 Docker Compose 프로젝트(.env, yml) 스캐폴딩 도구
    ├── setup-docker-compose.completion         # Bash 자동완성 스크립트
    └── README.md                               # 개별 도구 상세 설명서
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
sciectl install --catalog docker --target local

# 2. 개별 도구 설치 (개인 환경 ~/.local/bin, 사용자 자동완성 등록)
sciectl install --tool docker/dkcontls --target local
sciectl install --tool docker/dknetcli --target local
sciectl install --tool docker/dockmon --target local
sciectl install --tool docker/install-docker --target local
sciectl install --tool docker/install-docker-dev-config --target local
sciectl install --tool docker/pull-gitlab-images --target local
sciectl install --tool docker/setup-compose-service --target local
sciectl install --tool docker/setup-docker-compose --target local

# 3. 개별 도구 설치 (시스템 전역 /usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool docker/dkcontls --target global
sciectl install --tool docker/dknetcli --target global
sciectl install --tool docker/dockmon --target global
sciectl install --tool docker/install-docker --target global
sciectl install --tool docker/install-docker-dev-config --target global
sciectl install --tool docker/pull-gitlab-images --target global
sciectl install --tool docker/setup-compose-service --target global
sciectl install --tool docker/setup-docker-compose --target global
```
