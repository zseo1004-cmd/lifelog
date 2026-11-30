# 라이프 로그

통합 개인 생활 관리 앱 (PWA · 오프라인 동작)

## GitHub Pages 배포
1. 이 폴더의 파일 전체를 저장소 최상위에 업로드
2. 저장소 **Settings → Pages → Branch: main / (root)** 선택 후 Save
3. 1~2분 뒤 `https://계정명.github.io/저장소명/` 접속

## 모바일 홈 화면에 추가
- **iPhone(Safari)**: 공유 버튼 → 홈 화면에 추가
- **Android(Chrome)**: 메뉴(⋮) → 앱 설치 / 홈 화면에 추가

처음 한 번은 인터넷으로 접속해야 하며, 이후엔 오프라인에서도 실행됩니다.

## 업데이트할 때
`index.html`을 수정했다면 `sw.js`의 `CACHE = 'lifelog-v1'` 숫자를 올려야 기기에 반영됩니다.
