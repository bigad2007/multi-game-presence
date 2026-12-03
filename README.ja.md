<div align="center">

<p><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <b>日本語</b> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=MULTI-GAME%20PRESENCE&fontSize=38&fontColor=00F5D4&desc=Discord%20%E3%82%B2%E3%83%BC%E3%83%A0%E3%83%97%E3%83%AC%E3%82%BC%E3%83%B3%E3%82%B9%E3%81%AE%E3%83%AD%E3%83%BC%E3%83%86%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%20%C2%B7%20%E8%87%AA%E5%8B%95%E5%8F%8E%E9%9B%86&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="MULTI-GAME PRESENCE" width="100%" />

# 🎮 Multi-Game Presence

**Discord プロフィールのゲームを1本ずつ入れ替えて表示し、検出可能なゲーム一覧を自動で埋めていきます。**

<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Discord_Desktop-9B5DE5?style=for-the-badge&logo=discord&logoColor=000000" alt="Discord Desktop" />
<img src="https://img.shields.io/badge/Game_list-CDN_refresh-00F5D4?style=for-the-badge&labelColor=000000" alt="CDN list" />
<img src="https://img.shields.io/badge/Use-Educational-9B5DE5?style=for-the-badge&labelColor=000000" alt="Educational" />

</div>

---

## ✨ できること

| 機能 | 内容 |
|---|---|
| 🔄 自動ローテーション | 23〜38分間隔で次のゲームにプロフィール状態を切り替えます |
| 📚 ゲーム一覧の自動収集 | Discord の公開 `detectables/games.json` から検出可能なゲーム一覧を取得します |
| 🏆 バッチ収集 | 一度に5件ずつ、4秒間隔でゲームセッションを登録します |
| 💾 進捗の保存 | 処理済みのゲーム ID を `localStorage` に保存し、重複作業を避けます |
| 🧩 グローバル制御オブジェクト | `window.__multiGamePresence` で停止・次のゲーム・手動収集・初期化 |
| 🧹 元に戻す | 停止するとパッチしたストア関数をすべて元どおりに戻します |

---

## 🧠 しくみ

Discord デスクトップアプリの**内部ストアを包んで**ゲームが実行中のように見せ、その状態を**分析イベント (science)** としてサーバーに報告します。

```mermaid
flowchart TD
    A["スクリプト実行"] --> B{"すでに実行中?<br/>window.__multiGamePresence"}
    B -->|"はい"| Z["重複実行を遮断"]
    B -->|"いいえ"| C["webpack ランタイムから RunStore · Dispatcher を探索"]
    C -->|"失敗"| Z2["エラー: ストアが見つからない"]
    C --> D["ゲーム一覧を読み込み<br/>detectables/games.json"]
    D --> E{"100件以上か?"}
    E -->|"いいえ"| Z3["一覧が異常なので中止"]
    E -->|"はい"| F["認証情報を準備<br/>トークン · ユーザーID · 分析トークン · フィンガープリント"]
    F --> G["RunStore 関数をパッチ<br/>偽のプロセスを注入"]
    G --> H["イベントを Dispatch<br/>RUNNING_GAMES_CHANGE"]
    H --> I["science イベントを送信<br/>/api/v9/science"]
    I --> J["23〜38分後に次のゲーム"]
    J --> G
    F --> K{"AUTO_CLAIM が有効?"}
    K -->|"はい"| L["5件ずつバッチでセッション登録<br/>4秒間隔"]
    L --> M["処理済み ID を localStorage に保存"]
    M --> N["次のバッチ"]
```

### パッチされる関数

```text
getRunningGames()                  → 実際のゲーム + 偽のゲーム1件
getGameForPID(pid)                 → 偽の PID なら偽のゲーム
getVisibleGame()                   → 偽のゲームを優先
getVisibleRunningGames()           → 一覧に追加
getCandidateGames()                → 一覧に追加
getRunningDiscordApplicationIds()  → アプリ ID 集合に追加
```

### 2つの処理が並行して動きます

| | プロフィール表示 | ゲーム一覧の収集 |
|---|---|---|
| 何をするか | 「プレイ中」に見えるゲームを定期的に入れ替える | 過去のプレイ履歴にゲームを積み上げる |
| どうやって | ストアのパッチ + `dispatch` | `/api/v9/science` へセッションイベントを送信 |
| 間隔 | 23〜38分のランダム | 5件ずつ、4秒待機 |
| 設定値 | `MIN_CHANGE_MS` · `MAX_CHANGE_MS` | `AUTO_CLAIM` · `AUTO_CLAIM_COUNT` · `BATCH_GAMES` |

### ランダム性を入れた理由

- ゲーム切り替えの間隔を23〜38分で揺らし、開始時にゲームごとに25分ずつ時差 (`STAGGER_MINUTES`) を置きます。
- セッションイベントのタイムスタンプに120〜570msのジッターを入れます。
- 一覧の開始位置もランダムです。

機械的に同じ間隔が繰り返されないようにするための仕掛けです。

---

## 🗂️ 構成

```text
multi-game-presence/
├── multi-game-presence.js   # ストア探索 · パッチ · ローテーション · 収集 (全ロジック)
└── README.md
```

---

## 🚀 使い方

1. **Discord デスクトップアプリ**を起動します。(ブラウザ版は不可)
2. `Ctrl + Shift + I` → **Console** タブ。
3. 貼り付けがブロックされている場合は `allow pasting`(日本語: `貼り付けを許可`) を入力します。
4. `multi-game-presence.js` の内容を丸ごと貼り付けて Enter。
5. コンソールにゲーム数と現在のゲームが表示され、`AUTO_CLAIM` が有効なら自動収集が始まります。

### 制御コマンド

```js
window.__multiGamePresence.stop()          // 停止して元の状態に復元
window.__multiGamePresence.next()          // すぐに次のゲームへ
window.__multiGamePresence.claim(50, 1.5)  // 50件を1.5時間のセッションとして収集
window.__multiGamePresence.games           // ゲーム名の一覧
window.__multiGamePresence.current         // 現在のゲーム名
window.__multiGamePresence.claimedCount    // これまでに収集したゲーム数
window.__multiGamePresence.resetClaimed()  // 収集記録を初期化
```

### 設定値

| 定数 | 既定値 | 説明 |
|---|---|---|
| `MIN_CHANGE_MS` / `MAX_CHANGE_MS` | 23分 / 38分 | ゲーム切り替え間隔の範囲 |
| `AUTO_CLAIM` | `true` | 実行直後に自動収集 |
| `AUTO_CLAIM_COUNT` | 125 | 収集するゲーム数 (`Infinity` で全部) |
| `AUTO_CLAIM_HOURS` | 1.5 | 各ゲームセッションの長さ (時間) |
| `BATCH_GAMES` / `BATCH_DELAY_MS` | 5 / 4000 | バッチサイズとバッチ間の待機 |
| `STAGGER_MINUTES` | 25 | ゲーム間のセッション時差 |

---

## ⚠️ 注意

- **アカウント制裁のリスク:** クライアントのメモリ操作と分析イベントの偽装は、Discord の利用規約違反と判断される可能性があります。使用はすべて自己責任です。
- このスクリプトは **Discord デスクトップアプリ専用**です。アプリ更新で内部モジュールのパスが変わると動作しないことがあります。
- 一度に多く収集しすぎるとレート制限にかかることがあります。バッチサイズと待機時間を減らさない方が安全です。
- `localStorage` に保存されるのは**ゲーム ID の一覧**だけです。初期化すると最初から収集し直します。
- 実行中は Discord を閉じないでください。閉じるとパッチが消えます。
- バッジやゲーム一覧への反映は Discord が決めます。このスクリプトが結果を保証するものではありません。

---

## 📄 ライセンス & 免責

- 著作権は **비가드 (Bigad)** にあります。無断の複製・再配布・二次改変版の配布を禁じます。
- このプロジェクトは**教育および研究目的**で制作されました。使用によるアカウント制裁などの結果について、制作者は責任を負いません。

---

<div align="center">

### 🔗 作った人

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드) · 教育および研究目的</sub>

</div>
