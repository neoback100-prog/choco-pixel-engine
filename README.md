# 초코 도트 엔진 — PXS

**▶ 플레이: https://neoback100-prog.github.io/choco-pixel-engine/**

《초코의 밤 골목 붕어빵 배달》을 담은 작은 픽셀 게임 엔진입니다.
240×160 가상 화면에 코드로 그린 스프라이트와 **Galmuri11** 픽셀 글씨를 찍고, 내장 칩튠 효과음과 가상 패드 입력,
`localStorage` 기록 저장까지 한 페이지에서 파일 의존성 없이 돌아갑니다.

- 순수 HTML + CSS + JavaScript 한 장 (`index.html`) — 빌드 도구, 프레임워크, 외부 CDN 없음
- 그림·사운드 파일 없음 (스프라이트는 글자 격자, 소리는 Web Audio 합성)
- Android Chrome / Samsung Internet에서 **홈 화면에 추가**하면 standalone 앱처럼 열립니다 (`manifest.webmanifest`, `icon-192.png`, `icon-512.png`)

## 게임: 《초코의 밤 골목 붕어빵 배달》

눈 내리는 밤 골목, 붕어빵 표시가 뜬 집을 차례로 찾아가 **5채에 배달**하면 끝.
봉투 온도가 식으면 초코 주변의 어둠이 좁혀 오고, 화덕 곁에 서면 다시 따뜻해집니다.
배달을 마친 시간(최고 기록)은 이 기기의 브라우저 저장소에 남습니다.

### 조작

| 동작 | 모바일 | 키보드 |
| --- | --- | --- |
| 이동 | 화면 아래 방향 패드 (누르거나 드래그) | 방향키 / WASD |
| 빵 주기 | `빵 A` 버튼 | `A` · `Space` · `Enter` · `Z` |
| 다시 시작 | 상단 `다시` 버튼 | — |
| 소리 켜기/끄기 | 상단 `소리 켬/끔` 버튼 | — |
| 엔진 구조 보기 | 상단 `? 엔진 구조` 버튼 | — |

### 홈 화면에 추가 (Android)

1. Chrome 또는 Samsung Internet에서 위 주소를 엽니다.
2. 메뉴에서 **홈 화면에 추가**를 누릅니다.
3. 바탕 화면의 아이콘(밤하늘 위 분홍 `ㅊ`)을 누르면 주소창 없는 전체 화면으로 열립니다.

## PXS API

```js
const heart = PXS.art([".r.r.", "rlrrr", ".rrr.", "..r.."], { r: "#ff6f9c", l: "#ffd3e3" });

PXS.loop((dt) => {
  PXS.clear("#0b1026");
  PXS.sprite(heart, x, y);
  PXS.text("배달 0/5", 6, 3, { color: "#ffe9b0", size: 11 });
  x += PXS.input.vec().x * 48 * dt;
});
```

| API | 하는 일 |
| --- | --- |
| `PXS.art(grid, palette)` | 글자 격자를 픽셀 스프라이트 캔버스로 (`.` = 투명) |
| `PXS.flipH(sprite)` | 좌우 반전 복사본 |
| `PXS.clear(color)` | 240×160 화면 채우기 |
| `PXS.rect(x, y, w, h, color)` | 픽셀 사각형 |
| `PXS.sprite(s, x, y, flip?)` | 정수 픽셀 위치에 스프라이트 그리기 |
| `PXS.text(str, x, y, {color, size, align})` · `PXS.textW(str, size)` | 픽셀 글씨와 글자 너비 |
| `PXS.input.vec()` · `PXS.input.takeAct()` · `PXS.bindPad(el, cb)` | 키보드·가상 패드 입력 |
| `PXS.sfx.*` | 내장 Web Audio 칩튠 효과음 (`deliver, step, hum, breath, crackle, win, lose, ui, toggle`) |
| `PXS.storage.get/set` | `localStorage` 기록 저장 (try/catch) |
| `PXS.loop(update, render)` | `requestAnimationFrame` 루프 (dt 최대 50ms) |

## 파일 구성

```
index.html               엔진 + 샘플 게임 (한 페이지)
manifest.webmanifest     PWA 매니페스트 (standalone, 테마 #0b1021)
icon-192.png              앱 아이콘
icon-512.png              앱 아이콘 (고해상도)
assets/Galmuri11.woff     픽셀 글꼴 (보통)
assets/Galmuri11-Bold.woff 픽셀 글꼴 (굵게)
Galmuri-LICENSE.txt       글꼴 라이선스 전문 (SIL OFL 1.1)
.nojekyll                 GitHub Pages 정적 서빙용
```

## 글꼴과 라이선스

- **Galmuri11 / Galmuri11 Bold** — © 2019–2025 Lee Minseo (quiple), [SIL Open Font License 1.1](https://openfontlicense.org)
  - 원본: https://github.com/quiple/galmuri
  - 이 저장소의 WOFF는 같은 글꼴의 TTF를 웹용으로 줄여 `assets/`에 동봉한 것입니다. 라이선스 전문은 [`Galmuri-LICENSE.txt`](./Galmuri-LICENSE.txt)를 따릅니다.
- 그 밖의 코드·스프라이트·사운드는 이 저장소에 함께 들어 있습니다.
