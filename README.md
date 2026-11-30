<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=MULTI-GAME%20PRESENCE&fontSize=38&fontColor=00F5D4&desc=Discord%20%EA%B2%8C%EC%9E%84%20%ED%94%84%EB%A0%88%EC%A0%84%EC%8A%A4%20%EB%A1%A4%EB%A7%81%20%C2%B7%20%EC%9E%90%EB%8F%99%20%EC%BB%AC%EB%A0%89%ED%8C%85&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="MULTI-GAME PRESENCE" width="100%" />

# 🎮 Multi-Game Presence

**디스코드 프로필에 게임을 하나씩 갈아 끼우며 돌리고, 감지 가능한 게임 목록을 자동으로 채워 넣습니다.**

<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Discord_Desktop-9B5DE5?style=for-the-badge&logo=discord&logoColor=000000" alt="Discord Desktop" />
<img src="https://img.shields.io/badge/게임_목록-CDN_자동_갱신-00F5D4?style=for-the-badge&labelColor=000000" alt="CDN list" />
<img src="https://img.shields.io/badge/용도-교육·연구-9B5DE5?style=for-the-badge&labelColor=000000" alt="Educational" />

</div>

---

## ✨ 핵심 기능

| 기능 | 설명 |
|---|---|
| 🔄 자동 로테이션 | 23~38분 간격으로 다음 게임으로 프로필 상태를 바꿉니다 |
| 📚 게임 목록 자동 수집 | 디스코드의 공개 `detectables/games.json`에서 감지 가능한 게임 목록을 받아옵니다 |
| 🏆 배치 컬렉팅 | 한 번에 5개씩, 4초 간격으로 게임 세션을 등록합니다 |
| 💾 진행 상황 저장 | 이미 처리한 게임 ID를 `localStorage`에 저장해 중복 작업을 피합니다 |
| 🧩 전역 제어 객체 | `window.__multiGamePresence`로 중지·다음 게임·수동 수집·초기화 |
| 🧹 원상 복구 | 중지하면 패치한 스토어 함수를 전부 원래대로 되돌립니다 |

---

## 🧠 작동 원리

디스코드 데스크톱 앱의 **내부 스토어를 감싸서** 게임이 실행 중인 것처럼 보이게 하고, 그 상태를 **분석 이벤트(science)** 로 서버에 보고합니다.

```mermaid
flowchart TD
    A["스크립트 실행"] --> B{"이미 실행 중?<br/>window.__multiGamePresence"}
    B -->|"예"| Z["중복 실행 차단"]
    B -->|"아니오"| C["웹팩 런타임에서 RunStore · Dispatcher 탐색"]
    C -->|"실패"| Z2["오류: 스토어를 찾지 못함"]
    C --> D["게임 목록 로드<br/>cdn.discordapp.com/detectables/games.json"]
    D --> E{"100개 이상인가?"}
    E -->|"아니오"| Z3["목록이 비정상이라 중단"]
    E -->|"예"| F["인증 정보 준비<br/>토큰 · 유저 ID · 분석 토큰 · 핑거프린트"]
    F --> G["RunStore 함수 패치<br/>가짜 프로세스 주입"]
    G --> H["Dispatch: RUNNING_GAMES_CHANGE<br/>LOCAL_ACTIVITY_UPDATE"]
    H --> I["science 이벤트 전송<br/>/api/v9/science"]
    I --> J["23~38분 뒤 다음 게임"]
    J --> G
    F --> K{"AUTO_CLAIM 켜짐?"}
    K -->|"예"| L["게임 5개씩 배치로 세션 등록<br/>4초 간격"]
    L --> M["처리한 ID 를 localStorage 에 저장"]
    M --> N["다음 배치"]
```

### 패치되는 함수

```text
getRunningGames()                  → 실제 게임 + 가짜 게임 1개
getGameForPID(pid)                 → 가짜 PID면 가짜 게임
getVisibleGame()                   → 가짜 게임 우선
getVisibleRunningGames()           → 목록에 추가
getCandidateGames()                → 목록에 추가
getRunningDiscordApplicationIds()  → 앱 ID 집합에 추가
```

### 두 가지가 따로 돕니다

| | 프로필 표시 | 게임 목록 수집 |
|---|---|---|
| 무엇을 하나 | 지금 "플레이 중"으로 보이는 게임을 주기적으로 교체 | 지난 플레이 기록에 게임을 차곡차곡 등록 |
| 어떻게 | 스토어 패치 + `dispatch` | `/api/v9/science` 로 세션 이벤트 전송 |
| 간격 | 23~38분 무작위 | 5개 묶음, 4초 대기 |
| 설정값 | `MIN_CHANGE_MS` · `MAX_CHANGE_MS` | `AUTO_CLAIM` · `AUTO_CLAIM_COUNT` · `BATCH_GAMES` |

### 무작위성을 넣은 이유

- 게임 전환 간격을 23~38분으로 흔들고, 시작 시각에 게임마다 25분씩 시차(`STAGGER_MINUTES`)를 둡니다.
- 세션 이벤트의 타임스탬프에 120~570ms 지터를 넣습니다.
- 목록의 시작 위치도 무작위입니다.

기계적으로 같은 간격이 반복되지 않도록 한 장치입니다.

---

## 🗂️ 구조

```text
multi-game-presence/
├── multi-game-presence.js   # 스토어 탐색 · 패치 · 로테이션 · 수집 (전체 로직)
└── README.md
```

---

## 🚀 사용법

1. **디스코드 데스크톱 앱**을 실행합니다. (웹 버전 불가)
2. `Ctrl + Shift + I` → **Console** 탭.
3. 붙여넣기가 막혀 있으면 `allow pasting`(한국어: `붙여넣기 허용`)을 입력합니다.
4. `multi-game-presence.js` 내용을 통째로 붙여넣고 Enter.
5. 콘솔에 게임 수와 현재 게임이 표시되고, `AUTO_CLAIM`이 켜져 있으면 자동 수집이 시작됩니다.

### 제어 명령

```js
window.__multiGamePresence.stop()          // 중지하고 원래 상태로 복구
window.__multiGamePresence.next()          // 즉시 다음 게임으로
window.__multiGamePresence.claim(50, 1.5)  // 50개를 1.5시간짜리 세션으로 수집
window.__multiGamePresence.games           // 게임 이름 목록
window.__multiGamePresence.current         // 현재 게임 이름
window.__multiGamePresence.claimedCount    // 지금까지 수집한 게임 수
window.__multiGamePresence.resetClaimed()  // 수집 기록 초기화
```

### 설정 값

| 상수 | 기본값 | 설명 |
|---|---|---|
| `MIN_CHANGE_MS` / `MAX_CHANGE_MS` | 23분 / 38분 | 게임 전환 간격 범위 |
| `AUTO_CLAIM` | `true` | 실행 즉시 자동 수집 |
| `AUTO_CLAIM_COUNT` | 125 | 수집할 게임 수 (`Infinity`면 전체) |
| `AUTO_CLAIM_HOURS` | 1.5 | 각 게임 세션의 길이(시간) |
| `BATCH_GAMES` / `BATCH_DELAY_MS` | 5 / 4000 | 배치 크기와 배치 간 대기 |
| `STAGGER_MINUTES` | 25 | 게임 간 세션 시차 |

---

## ⚠️ 주의

- **계정 제재 위험:** 클라이언트 메모리 조작과 분석 이벤트 위조는 디스코드 이용약관 위반으로 판단될 수 있습니다. 사용은 전적으로 본인 책임입니다.
- 이 스크립트는 **디스코드 데스크톱 앱 전용**입니다. 앱 업데이트로 내부 모듈 경로가 바뀌면 동작하지 않을 수 있습니다.
- 한 번에 너무 많이 수집하면 요청 제한에 걸릴 수 있습니다. 배치 크기와 대기를 줄이지 않는 것이 좋습니다.
- `localStorage`에 저장되는 건 **게임 ID 목록**뿐입니다. 초기화하면 처음부터 다시 수집합니다.
- 실행 중에는 디스코드를 닫지 마세요. 닫으면 패치가 사라집니다.
- 배지·게임 목록 반영은 디스코드가 결정합니다. 이 스크립트가 결과를 보장하지 않습니다.

---

## 📄 라이선스 & 면책

- 저작권은 **비가드(Bigad)** 에게 있습니다. 무단 복제·재배포·2차 수정 배포를 금합니다.
- 이 프로젝트는 **교육 및 연구 목적**으로 제작되었습니다. 사용으로 인한 계정 제재 등 결과에 대해 제작자는 책임지지 않습니다.

---

<div align="center">

### 🔗 만든 사람

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드) · 교육 및 연구 목적</sub>

</div>

<details>
<summary><b>🇺🇸 English</b></summary>

### Multi-Game Presence

Runs inside the **Discord desktop app** console. It rotates your displayed "playing" game every 23–38 minutes and, in parallel, registers game sessions from Discord's public detectables list.

**How it works** — it finds the client's webpack runtime and grabs `RunStore` + `Dispatcher`, loads `https://cdn.discordapp.com/detectables/games.json` (aborting if the list is implausibly small), prepares auth (`token`, user id, analytics token, a stable executable fingerprint), then wraps `RunStore.getRunningGames`, `getGameForPID`, `getVisibleGame`, `getVisibleRunningGames`, `getCandidateGames` and `getRunningDiscordApplicationIds` so one synthetic game appears as running. Each switch is announced with `RUNNING_GAMES_CHANGE` and `LOCAL_ACTIVITY_UPDATE`. Collection posts session events to `/api/v9/science` in batches of 5 with a 4s gap, remembering handled game IDs in `localStorage`.

**Control** — `window.__multiGamePresence.stop() | next() | claim(count, hours) | resetClaimed() | games | current | claimedCount`.

**Timing** — jitter is deliberate: random switch intervals, a 25-minute stagger per game, 120–570ms jitter on event timestamps, and a random starting index.

> Educational and research purposes only. Memory patching and forged analytics events may violate Discord's Terms of Service; account consequences are yours. Results are decided by Discord, not by this script.

</details>
