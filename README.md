# dmlwjd85.github.io

쓱 가계부(`/gagyebu/`)와 쓱 교무수첩(`/All-in-One-Home/`)이 함께 쓰는 사용자 사이트예요.

## `/__/auth/` 폴더는 무엇인가요?

Firebase 로그인 도우미 파일을 이 주소에서 직접 내려주는 곳이에요.
Firebase 공식 문서 [signInWithRedirect best practices](https://firebase.google.com/docs/auth/web/redirect-best-practices)의 **Option 4 (Self-host the sign-in helper code)** 방식입니다.

- 앱의 `authDomain`을 `dmlwjd85.github.io`로 두면, 로그인 도우미가 앱과 **같은 출처**에서 돌아요.
  - 아이폰 홈 화면 앱(PWA)이나 Safari처럼 서드파티 저장소를 막는 브라우저에서도 로그인이 끝까지 이어져요.
  - Google 로그인 창에 `○○.firebaseapp.com` 대신 `dmlwjd85.github.io`가 보여요.
- 도우미 파일은 두 Firebase 프로젝트(gagyebu-b44fc2, sambong-world-2026)에서 똑같아서 한 벌로 함께 써요.
  설정값(apiKey 등)은 앱이 주소 뒤에 붙여 보내므로 파일 안에는 들어 있지 않아요.
- `/__/firebase/init.json`은 일부러 두지 않았어요. 없으면 도우미가 그 확인을 건너뛰기 때문에 두 프로젝트가 같이 쓸 수 있어요.
- GitHub Pages가 `__`로 시작하는 폴더를 빼먹지 않도록 `.nojekyll`을 둡니다.
- `handler`, `iframe`, `links`는 확장자 없는 주소로 불리므로 `.html`로 저장해 둡니다. (GitHub Pages가 `/handler` → `handler.html`로 찾아 줘요.)

## 파일 새로 받기

`.github/workflows/sync-auth-helpers.yml`이 매주 월요일에 Firebase에서 최신 파일을 받아, 바뀐 게 있으면 커밋해요.
손으로 돌리려면 Actions 탭에서 `workflow_dispatch`로 실행하면 됩니다.
