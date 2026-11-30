# Defguard Tools

Docker 기반 Defguard VPN 인프라의 운영 상태 점검 및 관리를 지원하는 CLI 도구 모음입니다.

## 📦 제공 도구 목록
| 도구명 | 설명 | 바로가기 |
| :--- | :--- | :--- |
| `defguard-versions` | Docker 기반 Defguard VPN 스택(Core, Gateway, Proxy, PostgreSQL) 상태 및 버전 점검 | [README](./defguard-versions/README.md) |

## 📂 디렉토리 구조
```text
.
├── README.md
└── defguard-versions/
    ├── defguard-versions
    ├── defguard-versions.completion
    ├── man/
    │   └── man1/
    │       └── defguard-versions.1
    └── README.md
```

## 🛠️ 공통 설치 안내

`sciectl` 도구를 사용하여 원격 저장소 `clone` 없이 개인 환경(`~/bin`) 또는 시스템 전역 경로(`/usr/local/bin`)에 간편하게 설치할 수 있습니다. 설치 시 Bash 자동완성 스크립트도 시스템 표준 경로에 자동으로 등록됩니다.

```bash
# 개인 환경 설치 (~/bin, 사용자 자동완성 등록)
sciectl install --tool defguard/defguard-versions --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 등록)
sciectl install --tool defguard/defguard-versions --target global
```
