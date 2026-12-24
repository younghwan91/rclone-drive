# rclone-drive

개인용 rclone 의 Google OAuth 동의 화면에 등록한 홈페이지·개인정보처리방침·이용약관 페이지다. 빌드·테스트·CI 가 없는 정적 HTML 이다.

## 브랜치
- 작업 PR 은 `develop` 으로 보내고 squash 머지한다: `gh pr create --base develop` (기본 브랜치가 `main` 이라 `--base` 를 빼면 `main` 으로 간다).
- `main` 은 `release/x.y.z` 와 `hotfix/` 만 받는다. GitHub Pages 가 `main` 을 배포하므로 머지하면 바로 공개된다.

## 고칠 때
- 파일 이름을 바꾸지 않는다. 동의 화면에 등록된 URL 이 깨진다.
- 방침 문구는 실제 rclone 사용과 맞아야 한다. 사용 방식이 바뀌면(예: 다른 클라우드로도 복사) `privacy.html` 을 고친다. 방침 내용은 README 에 옮겨 적지 않는다.
- PR 전에 HTML 을 검증한다(출력이 없으면 통과): `for f in *.html; do curl -s -H 'Content-Type: text/html; charset=utf-8' --data-binary @"$f" 'https://validator.w3.org/nu/?out=gnu'; done`
