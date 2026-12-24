<div align="center">

# rclone-drive

**개인용 Google Drive 백업·동기화 도구(rclone)의 OAuth 개인정보처리방침과 이용약관을 제공하는 GitHub Pages 사이트입니다.**

Google OAuth 동의 화면이 요구하는 공개 URL을 제공하기 위해 정적 HTML로 구성했습니다.

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

[사이트 열기](https://younghwan91.github.io/rclone-drive/) · [빠른 시작](#빠른-시작) · [페이지 구성](#페이지-구성) · [라이선스](#라이선스)

</div>

## 빠른 시작

외부 의존성 없이 인라인 스타일만 사용하는 정적 HTML입니다. 로컬에서 확인하려면 저장소 루트에서 아래 명령을 실행하고 브라우저로 <http://localhost:8000/>을 엽니다.

```bash
# 로컬 미리 보기
python3 -m http.server 8000
```

## 페이지 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 소개 — 소유자 본인 한 사람이 자기 Google Drive를 백업·동기화하는 데 쓰는 개인용 애플리케이션이며, 제3자에게 제공하는 서비스가 아님을 안내합니다 |
| `privacy.html` | 개인정보처리방침 — 데이터 이용·공유·보관·삭제와 접근 권한 철회 방법을 안내합니다 |
| `terms.html` | 이용약관 — 소유자 본인만 쓰는 개인용이며 보증 없이 있는 그대로 제공합니다. Google Drive 이용에는 Google의 약관이 적용됩니다 |

## 라이선스

MIT — [LICENSE](LICENSE).
