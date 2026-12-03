<div align="center">

<p><b>English</b> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=MULTI-GAME%20PRESENCE&fontSize=38&fontColor=00F5D4&desc=Discord%20game%20presence%20rotation%20%C2%B7%20automatic%20collecting&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="MULTI-GAME PRESENCE" width="100%" />

# 🎮 Multi-Game Presence

**Rotates one game at a time on your Discord profile, and fills the detectable game list automatically.**

<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Discord_Desktop-9B5DE5?style=for-the-badge&logo=discord&logoColor=000000" alt="Discord Desktop" />
<img src="https://img.shields.io/badge/Game_list-CDN_refresh-00F5D4?style=for-the-badge&labelColor=000000" alt="CDN list" />
<img src="https://img.shields.io/badge/Use-Educational-9B5DE5?style=for-the-badge&labelColor=000000" alt="Educational" />

</div>

---

## ✨ What it does

| Feature | Detail |
|---|---|
| 🔄 Automatic rotation | Switches the profile status to the next game every 23–38 minutes |
| 📚 Automatic game list | Pulls the detectable games from Discord's public `detectables/games.json` |
| 🏆 Batch collecting | Registers game sessions five at a time, four seconds apart |
| 💾 Progress saved | Handled game IDs go to `localStorage` so nothing is repeated |
| 🧩 Global control object | `window.__multiGamePresence` to stop, advance, collect manually or reset |
| 🧹 Clean restore | Stopping puts every patched store function back |

---

## 🧠 How it works

It **wraps the Discord desktop client's internal stores** so a game looks running, and reports that state to the server through **analytics events (`science`)**.

```mermaid
flowchart TD
    A["Run the script"] --> B{"Already running?<br/>window.__multiGamePresence"}
    B -->|"yes"| Z["Block the duplicate run"]
    B -->|"no"| C["Find RunStore · Dispatcher in the webpack runtime"]
    C -->|"failed"| Z2["Error: stores not found"]
    C --> D["Load the game list<br/>detectables/games.json"]
    D --> E{"More than 100 games?"}
    E -->|"no"| Z3["Abort: the list looks wrong"]
    E -->|"yes"| F["Prepare auth<br/>token · user ID · analytics token · fingerprint"]
    F --> G["Patch RunStore functions<br/>inject a fake process"]
    G --> H["Dispatch the event<br/>RUNNING_GAMES_CHANGE"]
    H --> I["Send the science event<br/>/api/v9/science"]
    I --> J["23–38 minutes later, next game"]
    J --> G
    F --> K{"AUTO_CLAIM on?"}
    K -->|"yes"| L["Register sessions in batches of 5<br/>4 seconds apart"]
    L --> M["Store handled IDs in localStorage"]
    M --> N["Next batch"]
```

### Patched functions

```text
getRunningGames()                  → real games + one fake game
getGameForPID(pid)                 → fake game for the fake PID
getVisibleGame()                   → fake game first
getVisibleRunningGames()           → added to the list
getCandidateGames()                → added to the list
getRunningDiscordApplicationIds()  → added to the app ID set
```

### Two jobs run side by side

| | Profile display | Game list collection |
|---|---|---|
| What it does | Replaces the game shown as "playing" on a timer | Registers games into your play history, one after another |
| How | Store patch + `dispatch` | Session events to `/api/v9/science` |
| Timing | Random 23–38 minutes | Batches of 5, 4 seconds apart |
| Settings | `MIN_CHANGE_MS` · `MAX_CHANGE_MS` | `AUTO_CLAIM` · `AUTO_CLAIM_COUNT` · `BATCH_GAMES` |

### Why the randomness

- Switch intervals wander between 23 and 38 minutes, and each game gets a 25-minute offset (`STAGGER_MINUTES`) at start.
- Session event timestamps carry 120–570 ms of jitter.
- The list starts at a random position.

All of it keeps the same mechanical interval from repeating.

---

## 🗂️ Structure

```text
multi-game-presence/
├── multi-game-presence.js   # store discovery · patching · rotation · collecting (all of it)
└── README.md
```

---

## 🚀 Usage

1. Start the **Discord desktop app**. (The web client will not work.)
2. `Ctrl + Shift + I` → **Console** tab.
3. If pasting is blocked, type `allow pasting`.
4. Paste the whole of `multi-game-presence.js` and press Enter.
5. The console prints the game count and the current game; with `AUTO_CLAIM` on, collecting starts immediately.

### Control commands

```js
window.__multiGamePresence.stop()          // stop and restore the original state
window.__multiGamePresence.next()          // switch to the next game now
window.__multiGamePresence.claim(50, 1.5)  // collect 50 games as 1.5-hour sessions
window.__multiGamePresence.games           // list of game names
window.__multiGamePresence.current         // current game name
window.__multiGamePresence.claimedCount    // games collected so far
window.__multiGamePresence.resetClaimed()  // clear the collection record
```

### Settings

| Constant | Default | Meaning |
|---|---|---|
| `MIN_CHANGE_MS` / `MAX_CHANGE_MS` | 23 min / 38 min | Range between game switches |
| `AUTO_CLAIM` | `true` | Start collecting as soon as it runs |
| `AUTO_CLAIM_COUNT` | 125 | Games to collect (`Infinity` for all) |
| `AUTO_CLAIM_HOURS` | 1.5 | Length of each game session, in hours |
| `BATCH_GAMES` / `BATCH_DELAY_MS` | 5 / 4000 | Batch size and wait between batches |
| `STAGGER_MINUTES` | 25 | Offset between game sessions |

---

## ⚠️ Cautions

- **Risk of account action:** manipulating client memory and forging analytics events may be considered a violation of Discord's Terms of Service. Use is entirely your own responsibility.
- The script is for the **Discord desktop app only**. If an app update moves the internal module paths, it may stop working.
- Collecting too much at once can hit rate limits. Do not lower the batch size or the waits.
- Only the **list of game IDs** goes into `localStorage`. Resetting it starts the collection over.
- Do not close Discord while it runs. Closing it makes the patch disappear.
- Discord decides whether badges and game lists reflect any of this. The script does not guarantee the outcome.

---

## 📄 Licence & disclaimer

- Copyright belongs to **비가드 (Bigad)**. Copying, redistribution and redistribution of modified versions are not permitted.
- This project was built for **educational and research purposes**. The author is not responsible for account action or other outcomes of use.

---

<div align="center">

### 🔗 Built by

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드) · educational and research use</sub>

</div>
