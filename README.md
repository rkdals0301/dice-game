# 주사위 게임

두 주사위를 굴려 결과를 확인하고 점수와 플레이 기록을 남기는 React 웹 게임입니다. 초기화 버튼으로 점수와 기록을 지웁니다. [브라우저에서 플레이](https://rkdals0301.github.io/dice-game/)

## 실행과 검사

Node.js 22.13 이상인 22.x 또는 Node.js 24 이상이 필요합니다.

```sh
npm ci
npm start
```

```sh
npm run build
npx playwright install chromium
npm test
```

게임 화면과 상태는 [App.jsx](src/App.jsx), 주사위 굴리기와 초기화 시나리오는 [브라우저 테스트](tests/game.spec.mjs)에 있습니다.
