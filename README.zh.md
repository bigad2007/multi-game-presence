<div align="center">

<p><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <b>中文</b></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=MULTI-GAME%20PRESENCE&fontSize=38&fontColor=00F5D4&desc=Discord%20%E6%B8%B8%E6%88%8F%E7%8A%B6%E6%80%81%E8%BD%AE%E6%8D%A2%20%C2%B7%20%E8%87%AA%E5%8A%A8%E6%94%B6%E9%9B%86&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="MULTI-GAME PRESENCE" width="100%" />

# 🎮 Multi-Game Presence

**在 Discord 资料上一次显示一款游戏并轮换，同时自动填写可检测的游戏列表。**

<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Discord_Desktop-9B5DE5?style=for-the-badge&logo=discord&logoColor=000000" alt="Discord Desktop" />
<img src="https://img.shields.io/badge/Game_list-CDN_refresh-00F5D4?style=for-the-badge&labelColor=000000" alt="CDN list" />
<img src="https://img.shields.io/badge/Use-Educational-9B5DE5?style=for-the-badge&labelColor=000000" alt="Educational" />

</div>

---

## ✨ 功能

| 功能 | 说明 |
|---|---|
| 🔄 自动轮换 | 每隔 23–38 分钟把资料状态切换到下一款游戏 |
| 📚 自动收集游戏列表 | 从 Discord 公开的 `detectables/games.json` 获取可检测游戏列表 |
| 🏆 批量收集 | 每次 5 个、间隔 4 秒注册游戏会话 |
| 💾 保存进度 | 已处理的游戏 ID 存入 `localStorage`，避免重复 |
| 🧩 全局控制对象 | `window.__multiGamePresence` 用于停止、下一个、手动收集、重置 |
| 🧹 还原 | 停止时把所有改写过的 store 函数恢复原样 |

---

## 🧠 工作原理

它**包装 Discord 桌面客户端的内部 store**，让游戏看起来正在运行，并把该状态作为**分析事件（science）**上报给服务器。

```mermaid
flowchart TD
    A["运行脚本"] --> B{"已在运行?<br/>window.__multiGamePresence"}
    B -->|"是"| Z["阻止重复运行"]
    B -->|"否"| C["从 webpack 运行时查找 RunStore · Dispatcher"]
    C -->|"失败"| Z2["错误: 找不到 store"]
    C --> D["加载游戏列表<br/>detectables/games.json"]
    D --> E{"超过 100 个?"}
    E -->|"否"| Z3["列表异常，中止"]
    E -->|"是"| F["准备认证信息<br/>令牌 · 用户 ID · 分析令牌 · 指纹"]
    F --> G["改写 RunStore 函数<br/>注入假进程"]
    G --> H["派发事件<br/>RUNNING_GAMES_CHANGE"]
    H --> I["发送 science 事件<br/>/api/v9/science"]
    I --> J["23–38 分钟后下一款游戏"]
    J --> G
    F --> K{"AUTO_CLAIM 开启?"}
    K -->|"是"| L["每批 5 个注册会话<br/>间隔 4 秒"]
    L --> M["把已处理 ID 存入 localStorage"]
    M --> N["下一批"]
```

### 被改写的函数

```text
getRunningGames()                  → 真实游戏 + 一个假游戏
getGameForPID(pid)                 → 假 PID 返回假游戏
getVisibleGame()                   → 优先返回假游戏
getVisibleRunningGames()           → 加入列表
getCandidateGames()                → 加入列表
getRunningDiscordApplicationIds()  → 加入应用 ID 集合
```

### 两条线并行运行

| | 资料显示 | 游戏列表收集 |
|---|---|---|
| 做什么 | 定时替换显示为“正在游玩”的游戏 | 把游戏一条条登记进游玩记录 |
| 怎么做 | 改写 store + `dispatch` | 向 `/api/v9/science` 发送会话事件 |
| 间隔 | 随机 23–38 分钟 | 每批 5 个，间隔 4 秒 |
| 配置 | `MIN_CHANGE_MS` · `MAX_CHANGE_MS` | `AUTO_CLAIM` · `AUTO_CLAIM_COUNT` · `BATCH_GAMES` |

### 为什么要加入随机

- 切换间隔在 23–38 分钟之间浮动，启动时给每款游戏 25 分钟的错开量（`STAGGER_MINUTES`）。
- 会话事件的时间戳加入 120–570ms 抖动。
- 列表的起始位置也是随机的。

目的都是不让机械式的相同间隔反复出现。

---

## 🗂️ 结构

```text
multi-game-presence/
├── multi-game-presence.js   # store 查找 · 改写 · 轮换 · 收集（全部逻辑）
└── README.md
```

---

## 🚀 使用方法

1. 启动 **Discord 桌面应用**（网页版不行）。
2. `Ctrl + Shift + I` → **Console** 标签。
3. 如果粘贴被阻止，输入 `allow pasting`（中文：`允许粘贴`）。
4. 粘贴 `multi-game-presence.js` 的全部内容并回车。
5. 控制台会显示游戏数量和当前游戏；若 `AUTO_CLAIM` 开启，会自动开始收集。

### 控制命令

```js
window.__multiGamePresence.stop()          // 停止并恢复原状
window.__multiGamePresence.next()          // 立刻切到下一款游戏
window.__multiGamePresence.claim(50, 1.5)  // 以 1.5 小时的会话收集 50 个
window.__multiGamePresence.games           // 游戏名称列表
window.__multiGamePresence.current         // 当前游戏名
window.__multiGamePresence.claimedCount    // 目前已收集的游戏数
window.__multiGamePresence.resetClaimed()  // 清空收集记录
```

### 配置

| 常量 | 默认 | 说明 |
|---|---|---|
| `MIN_CHANGE_MS` / `MAX_CHANGE_MS` | 23 分 / 38 分 | 游戏切换间隔范围 |
| `AUTO_CLAIM` | `true` | 运行后立即自动收集 |
| `AUTO_CLAIM_COUNT` | 125 | 要收集的游戏数（`Infinity` 为全部） |
| `AUTO_CLAIM_HOURS` | 1.5 | 每个游戏会话的长度（小时） |
| `BATCH_GAMES` / `BATCH_DELAY_MS` | 5 / 4000 | 批大小与批间等待 |
| `STAGGER_MINUTES` | 25 | 游戏之间会话的错开量 |

---

## ⚠️ 注意

- **账号被封禁的风险：** 操作客户端内存和伪造分析事件可能被判定为违反 Discord 服务条款。使用完全由自己承担后果。
- 本脚本**仅适用于 Discord 桌面应用**。应用更新改变内部模块路径时可能失效。
- 一次收集太多可能触及限流。不要降低批大小和等待时间。
- `localStorage` 里只保存**游戏 ID 列表**。重置后会从头收集。
- 运行期间不要关闭 Discord，关闭会让改写消失。
- 徽章与游戏列表是否反映由 Discord 决定，这个脚本不保证结果。

---

## 📄 许可与免责

- 版权归 **비가드 (Bigad)** 所有。禁止擅自复制、再分发以及修改后再分发。
- 本项目为**教学与研究目的**制作。因使用导致的账号处罚等结果，作者不承担责任。

---

<div align="center">

### 🔗 作者

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드) · 教学与研究目的</sub>

</div>
