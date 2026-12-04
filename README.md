# CowCow Counter (牛牛計算器)

A lightweight, single-file static web app hosted on GitHub Pages (`aaronnnnndesu.github.io`) for counting round-by-round points in the **CowCow (牛牛)** card game with friends.

> **Primary target device:** **iPhone (iOS Safari)**. All UI, input, and keyboard changes must prioritize mobile touch ergonomics and iOS Safari behavior.

---

## Project Structure & Stack

- **Zero-build static site:** No bundler, no `package.json`, no backend, no build step. Pushing to `main` deploys directly to GitHub Pages.
- **Files:**
  - `index.html` — Entire application (CSS, Vue 2 template, and JavaScript logic in one file).
  - `README.md` — Project documentation and AI development guide.
- **CDN Dependencies (in `index.html`):**
  - Pure custom CSS with `:root` / `[data-theme]` design tokens (no Bootstrap dependency)
  - Vue `2.6.10` (`vue.js` via jsDelivr)
  - Firebase `10.14.1` compat SDK (`firebase-app-compat.js`, `firebase-auth-compat.js`, `firebase-database-compat.js`) for saving game records & yearly rankings
- **Built-in Theme Switcher (`cowcow_theme` in `localStorage`):**
  - 4 themes switchable from Stage 1's theme strip or Stage 2/3's `🎨` Theme Picker modal: `felt` (`🃏 豪華牌檯`), `neon` (`🌃 霓虹夜場`), `arcade` (`🎲 潮玩桌遊`), and `ios` (`🖤 極簡暗黑`).

---

## Core Game Logic (Zero-Sum Host Accounting)

- **Players (Database-backed roster under `/players`):**
  - Default players (`DEFAULT_PLAYERS`, seeded once into Firebase `/players` as `p0`–`p9` with `_seeded: true`): `🐮 牙豆`, `🐷 牙雞`, `🐰 牙權`, `🐘 牙辰`, `🐶 Jayden`, `🐔 牙諾`, `🐵 牙濤`, `🐸 牙豬`, `🐭 牙淇`, `🐼 小雞`.
  - **Player Edit Page (`stage === 3`, `⚙️ 編輯玩家`):** Dedicated page accessible from Stage 1 to view, edit (`name` & `icon`), add, or delete any player (including the original 10), syncing changes to Firebase `/players` and `localStorage` (`cowcow_players_roster`). Enforces a minimum of 2 players in the roster.
  - **Add / Edit Player Modal (`openAddPlayerModal` / `openEditPlayerModal` → `confirmPlayerForm`):** Shared modal with a 38-emoji picker grid + custom emoji input and live preview, preventing empty or duplicate names.
  - **Pre-Game Selection (Stage 1):** Pick which players are playing via the toggle grid (`activePlayers`) with quick `全選` / `清除` buttons (requires 2–10 players to start; enforces `MAX_PLAYERS_PER_GAME = 10` per game).
  - **Mid-Game Add / Remove (`👥 加減玩家` / `toggleActivePlayerInGame`):** Add late joiners or remove players who leave early (enforces 2–10 active players, auto-transfers `host` if the current host leaves, and preserves departed players' accumulated scores and `played` flags for saving/ranking).
  - Player name inputs on Stage 2 are read-only (`tabindex="-1"`).
- **Host / 轉莊 (`host`):**
  - Defaults to the first active player (`activePlayerIndices[0]`, e.g., `🐮 牙豆` if playing), marked with `👑` and highlighted with `.host-row`.
  - **轉莊 (`openTransferHostModal` / `selectNewHost`):** Tapping `👑 轉莊` opens a picker modal showing active players plus a one-tap `下一位輪莊` (`nextActiveHostIndex`) button. Tapping any active non-host player's emoji also opens a quick `轉莊` confirmation modal (`openChangeHostModal` → `changeHost`).
- **Round Scoring (`nextRound`) & Current-Game Round Log (`📊 每局`):**
  - Each non-host player enters their round profit/loss in `profit[i]` (**positive or negative integers**, e.g. `10` or `-20`). Leaving an absent player's input blank adds `0`.
  - The host has no profit input; the host's score is automatically calculated as the negated sum of all non-host profits (`totalProfit[host] -= sum`), keeping total points zero-sum.
  - Submitting a round increments `round`, saves snapshots to `previusTotalProfit` and `previousPlayed`, appends the round breakdown (host, per-player round delta, and running cumulative total) to the **in-memory** `roundHistory` array (NOT saved to Firebase), resets `profit` to `null`, and sets `canReverse = true`.
  - **`📊 每局` (`openRoundHistoryModal`):** View every completed round of the current game in reverse-chronological order (purely local/in-memory, resets on `startGame()`).
- **Single-Step Undo (`reverse`):** Restores `totalProfit` and `played` from `previusTotalProfit` / `previousPlayed`, pops the latest entry from `roundHistory`, decrements `round`, clears `profit`, and sets `canReverse = false` (`:disabled="!canReverse"` on `#button5`).
- **Cloud Storage, Ranking & History (Firebase Realtime Database `/history` & `/players`):**
  - Uses silent Firebase Anonymous Auth (`signInAnonymously`) on load; degrades gracefully to local-only mode if offline.
  - **Players Roster (`/players`):** Stores all players (including the seeded original 10 `p0`–`p9` and any newly added players) with stable IDs so edits sync across devices; cached locally in `localStorage` (`cowcow_players_roster`).
  - **Save Game (`openSaveHistoryModal` → `saveGameToHistory`):** Archives all players' scores (`playerId`, `emoji`, `name`, `total`, `played`), round count, `year`, timestamp, and optional note under `/history/{pushId}` (per-round breakdown is intentionally NOT stored).
  - **Yearly Ranking (`openRankingModal` / `rankingStats`):** Aggregates total net profit, games played, wins, losses, and average per game across all players (matching by `playerId` first, then `name` for legacy records), with a **Year filter** (`availableYears`: individual years + `全部年份`).
  - **Game History (`openHistoryModal`):** Lists saved games filtered by the same Year filter, with delete support (`deleteHistoryItem`).

---

## Code Map (`index.html`)

| Section | Key Elements / Identifiers |
| :--- | :--- |
| **Styles (`<style>`)** | `.page1`, `.player-picker-box`, `.picker-grid`, `.picker-player-btn`, `.manage-player-btn`, `.add-player-preview`, `.emoji-grid`, `.emoji-pick-btn`, `.edit-page`, `.edit-player-card`, `.round-entry-row`, `#page2`, `.player-row`, `.host-row`, `input`, `#button1`, `#button2`, `#button5`, `#managePlayersBtn`, `#transferHostBtn`, `#button6`, `#button7`, `.modal`, `.modal-content`, `.list-modal-content`, `.year-pill`, `.ranking-row`, `.host-grid`, `.history-card` |
| **Stage 1 (`#page1`)** | Title (`🐷豬大哥🐷 / 牛牛計算器`), player selection grid (`➕ 新增玩家` / `全選` / `清除`), Start button (`#button1`), Edit Players button (`⚙️ 編輯玩家`), Ranking button (`🏆 排行榜`), and History button (`📜 歷史紀錄`) |
| **Stage 2 (`#page2`)** | Top bar (current 莊家 badge, `👥 加減玩家`, `👑 轉莊`, `📊 每局`, `💾 儲存`, `🏆 排行`, `📜 紀錄`, `🏠 Home`), Round display (`#round`), dynamic active player rows (`v-for="idx in activePlayerIndices"`), action buttons (`#bottomDiv`: `#button5` undo, `#managePlayersBtn` 玩家, `#transferHostBtn` 轉莊, `#button2` Next Round), and modals (`showModal`, `showChangeHostModal`, `showManagePlayersModal`, `showAddPlayerModal`, `showTransferHostModal`, `showRoundHistoryModal`, `showSaveModal`, `showRankingModal`, `showHistoryModal`) |
| **Stage 3 (`#page3`)** | Player Edit Page (`⬅️ 返回`, `➕ 新增玩家`, and editable list of all database players with `✏️ 編輯` / `🗑️ 刪除`) |
| **Vue `data` & `computed`** | `stage`, `round`, `playerIds`, `playerOrders`, `rowEmojis`, `playerNames`, `activePlayers`, `activePlayerIndices`, `activePlayerCount`, `nextActiveHostIndex`, `profit`, `totalProfit`, `previusTotalProfit`, `played`, `previousPlayed`, `roundHistory`, `reversedRoundHistory`, `canReverse`, `host`, `tempHost`, `emojiChoices`, `playerFormMode`, `editingPlayerIndex`, `newPlayerName`, `newPlayerIcon`, `saveNote`, `historyList`, `selectedYear`, `availableYears`, `filteredHistory`, `rankingStats`, `currentGamePreview` |
| **Vue `methods`** | `applyPlayerRoster`, `appendPlayerSlot`, `saveLocalPlayersRoster`, `loadLocalPlayersRoster`, `syncPlayersFromCloud`, `openEditPlayersPage`, `openAddPlayerModal`, `openEditPlayerModal`, `confirmPlayerForm`, `deletePlayerFromRoster`, `toggleStartPlayer`, `selectAllPlayers`, `clearSelectedPlayers`, `startGame`, `openRoundHistoryModal`, `goHome`, `openManagePlayersModal`, `toggleActivePlayerInGame`, `openTransferHostModal`, `selectNewHost`, `openSaveHistoryModal`, `saveGameToHistory`, `openRankingModal`, `openHistoryModal`, `loadHistory`, `deleteHistoryItem`, `nextRound`, `reverse`, `openModal`, `openChangeHostModal`, `changeHost`, `closeModal`, `isLastProfitInput`, `focusNextProfit` |

---

## iPhone / iOS Safari Guidelines (Critical)

1. **Keep `<input type="number">` without `inputmode="numeric"` or `pattern="[0-9]*"`:**
   - Players must enter **negative numbers** (`-`) and use the keyboard's **Return / Next** key.
   - Plain `type="number"` opens iOS Safari's numbers-and-punctuation keyboard (which includes `-` and the Return/Next key), whereas `inputmode="numeric"` / `pattern="[0-9]*"` opens the 0–9 phone pad with neither `-` nor a Return key.
2. **Return / Next key focus flow:**
   - Each profit input (`class="profit-input"`) is wrapped in an inline `<form @submit.prevent="focusNextProfit($event)">`, uses `:enterkeyhint="isLastProfitInput(i) ? 'done' : 'next'"`, and listens to `@keydown.enter.prevent="focusNextProfit($event)"`.
   - Always call `.focus()` **synchronously** inside the user event handler (never inside `setTimeout` or `$nextTick`), otherwise iOS Safari drops the user gesture and dismisses the keyboard.
   - Read-only `totalProfit` inputs use `tabindex="-1"` so keyboard navigation skips them.
3. **Mobile layout:** Preserve large tap targets and `100dvh` sizing suited for portrait iPhone screens.

---

## Conventions & Known Quirks

- **File encoding:** `index.html` is currently stored as **UTF-16LE with BOM** (`git diff` displays it as a binary file). Be careful to preserve emojis and Traditional Chinese text when editing.
- **Language / Tone:** Alerts and headings use playful **Traditional Chinese (Cantonese)** (e.g., `老友揀咗人數先開始唔該`, `喂大佬啲牌都唔夠派喇`, `你得一條友點玩牛牛呀`), while buttons/modals use short English labels. Keep this tone unless asked to change it.
- **Existing quirks / notes in `index.html`:**
  - `previusTotalProfit` (original spelling) holds the 1-round undo snapshot.
  - Row emojis in the template match `STATIC_PLAYERS` (`🐮 🐷 🐰 🐘 🐶 🐔 🐵 🐸 🐭 🐼`), and `#button5` disabled state is bound to `:disabled="!canReverse"`.
  - Saved game records live in Firebase Realtime Database under `/history` and power both the year-filtered Ranking and History views; active round scoring still works locally if offline.
  - `nextRound()` guards against empty (`""`) / `NaN` profit inputs before adding to totals.

---

## Guidelines for AI Assistants

- Keep changes minimal and self-contained inside `index.html` (no build tools or heavy dependencies unless explicitly requested).
- Do not refactor working template sections (such as converting the 10 player rows or changing emojis/copy) unless the task specifically asks for it.
- When editing input behavior, always verify how **host skipping**, **轉莊 (`selectNewHost` / `changeHost`)**, and **iOS Safari keyboard behavior** interact.
- After editing, check for syntax validity, preserve emojis/Chinese characters, and keep changes easy to test directly by opening `index.html` in a browser or on iPhone Safari.
