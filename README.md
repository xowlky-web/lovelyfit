# 러블리핏 수선실

가게 수선 접수·작업·매출을 관리하는 단일 HTML 웹앱입니다. 같은 주소를 두 기기(아내분 아이폰 · 태진 님 안드로이드폰)에서 열면 Firebase Realtime Database로 접수 내용이 실시간으로 함께 보입니다.

- 앱: https://xowlky-web.github.io/lovelyfit/
- 데이터: Firebase `lovelyfit-501ae` 의 `shops/lovelyfit-main` (매장 데이터 키 `lovelyfit-main`)
- 고객 정보는 Firebase에만 저장되며 이 저장소에는 앱 화면(index.html)만 있습니다.

## 계정 · 보안 규칙 (Firebase Auth)

- 앱은 **Firebase Auth 이메일/비밀번호 로그인** 후에만 `shops/{매장키}` 를 읽고 씁니다. 로그인 세션은 LOCAL 유지라 매장 태블릿은 최초 1회만 로그인하면 계속 유지됩니다.
- 접근 권한은 Realtime Database 의 `members/{uid}/shops/{매장키}: true` 로 줍니다(권한 변경은 Firebase 콘솔에서만).
- 규칙 원본: [`database.rules.json`](database.rules.json) — `shops/$shopId` 는 해당 매장의 `members` 만 읽기·쓰기, `members/$uid` 는 본인만 읽기(쓰기는 콘솔 전용).
- 로그인 화면에는 매장명·이메일·비밀번호·비밀번호 재설정 메일이 있고, 로그아웃은 [설정] 탭 → 👤 매장 계정 카드에 있습니다.
- `pay.html`(계좌이체 QR)과 `home/`(공식 홈페이지)은 로그인과 무관한 정적 페이지입니다.

## 고칠 때

`index.html`을 수정해 `main`에 푸시하면 GitHub Pages에 그대로 반영됩니다(1~2분).

## 공식 홈페이지 (`home/`)

손님용 수선실 안내와 사장님용 스마트관리 도입안내를 한 페이지에 담은 공식 홈페이지입니다. 상단 탭으로 오가며(`#store` / `#business`, `?tab=business`), 앱(`index.html`)·계좌이체(`pay.html`)와는 별개 파일입니다.

- 주소: https://xowlky-web.github.io/lovelyfit/home/
- 파일: `home/index.html` + `home/assets/` (로고·실제 화면 캡처·오픈채팅 QR)
- 메뉴판은 `index.html`의 `const MENU`(9개 대분류·92개 품목)를 옮겨 둔 것이라, 앱 메뉴판을 바꾸면 `home/index.html`의 `MENU`도 함께 맞춰 주세요.
