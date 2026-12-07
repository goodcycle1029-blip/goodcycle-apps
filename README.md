# goodcycle-apps

굳사이클의 **가벼운 웹앱**을 따로 배포하는 GitHub Pages 저장소.

- 공개 주소: `https://goodcycle1029-blip.github.io/goodcycle-apps/`

## 무엇을 두나

- 본사 현황판 · B2B 주문 · 게임 · 음악실처럼 독립적으로 돌아가는 가벼운 웹앱
- 앱마다 폴더 하나: `apps/{앱이름}/index.html`

## 지킬 것

- `goodcycle1029-blip.github.io` 저장소는 그대로 둔다. 그쪽 주소로 이미 열려 있는 화면은 옮기지 않는다. 옮길 일이 생기면 그쪽에 같은 주소로 넘겨주는 짧은 페이지(리다이렉트)를 남긴 뒤 옮긴다.
- 앱끼리 파일을 직접 가져다 쓰지 않는다. 공통 파일이 필요하면 `shared/` 에 두고 경로로 참조한다.
- 개인정보·API 키·비밀번호를 넣지 않는다. 이 저장소는 누구나 볼 수 있다.

## 폴더 (예정)

```
apps/company/     본사 현황판
apps/b2b/         B2B 주문
apps/games/       미니게임 모음
apps/palette/     음악실
shared/           공통 CSS · 스크립트 · 아이콘
```
