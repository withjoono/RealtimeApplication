# live-site — livecompetition-rate.web.app 에 올라가는 정적 사이트

예전 실시간 경쟁률 앱(라이브 컴피티션) 자리. 지금은 수시·정시를 고르는 첫 화면과 **2026 정시 경쟁률** 화면만 둔다.

- `/` — 수시·정시 고르기. 수시는 T수시(tsusi.kr)로 보낸다.
- `/jungsi/` — **정시는 T정시로 바로 보내지 않고, 이 자리에서 2026 정시 원서접수 마감 경쟁률을 보여 준 뒤 T정시로 안내한다**(2026-12-16 Junho).
  "T정시를 쓰면 원서접수 기간(2027.1.4~1.7)에 올해 경쟁률을 이 화면처럼 보여 드립니다."
- 데이터 `public/data/jungsi-2026.json`, `jungsi-2026-summary.json` 은 Jungsi 리포
  `jungsi-frontend/scripts/build-competition-2026.mjs` 가 만든 `public/data/competition-2026.json`, `src/data/competition-2026-showcase.json` 사본이다.
  거기서 다시 만들면 여기로 복사한다.

## 배포

**실제로 배포하는 곳은 PC의 `E:\Dev\github\Application-Rate` 다.** 그 폴더의 루트 `firebase.json` 이 `public: "landing"` 이고(로컬에서만 바뀐 상태), `landing/` 에 이 폴더의 `public/` 과 같은 파일이 들어 있다(2026-12-16 복사). 그 폴더에서:

```
firebase deploy --only hosting
```

아래는 이 저장소만 받은 경우의 방법이다.

Firebase 프로젝트가 T정시(`jungsi-front`)와 다르다 — **`livecompetition-rate`**. T정시 리포에 push 해도 여기는 바뀌지 않는다.

```bash
cd live-site
firebase deploy --only hosting --project livecompetition-rate
```

리포 루트의 `firebase.json` 은 옛 React 앱(`frontend/dist`)용이다. 루트에서 배포하면 옛 앱이 올라가니 **반드시 `live-site` 안에서** 배포한다.
