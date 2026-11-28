# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

**벌칙 게임 파티** — a mobile-first web party game (Korean UI). Friends play mini-games, get ranked per round, and the final loser (or winner, per setting) gets a penalty picked by a roulette. Three modes:
- **한 폰으로 하기**: one phone passed between players.
- **온라인 방**: host creates a room, shares an invite link (`?room=CODE`), everyone plays on their own phone; results sync live.
- **혼자 하기**: pick any mini-game and play alone; the best record per game is kept in `localStorage` as `soloBest` (`{ [gameId]: { value, label } }`, compared with `higherBetter`). Flow: `showSolo → showSoloIntro → runMiniGame → showSoloResult`.

Everything is plain HTML/CSS/JS with no build step, no dependencies to install, and no tests. `index.html` is the whole game (~1900 lines). `star-dodge.html` is the original standalone game, linked from the title screen as "클래식 모드".

## Run, test, deploy

- **Run locally**: `python -m http.server 8000 --bind 0.0.0.0` in this folder, open `http://localhost:8000/`. Phones on the same Wi-Fi can use the PC's LAN IP. Open through a server rather than as a `file:`/`data:` URL: the browser-pane preview of a local file is a `data:` URL where `localStorage` throws (all storage access is wrapped in `store.get/set` for this reason).
- **Testing is manual in a browser** at phone sizes (360×640 small, 390×844 normal). Useful from the console: call screen functions directly (`showSetup()`, `startParty()`, `showRoundResult()`, `showFinal()`), run a mini-game alone with `runMiniGame(GAMES.find(g => g.id === 'mole'), {name:'x', color:'#3EE0F0', round:'1/1'}, (v, l) => console.log(v, l))`, and check fit with `app.scrollHeight - innerHeight` (must be ≤ 0 on game screens).
- **Testing online mode with two "phones"** in one browser: open the host on `http://localhost:8000/` and the guest on `http://127.0.0.1:8000/?room=CODE`. Different origins mean separate `localStorage`, so each gets its own player id. Two tabs on the same origin share `MY_ID` and the guest would be treated as the host.
- **Deploy**: GitHub Pages serves the `main` branch root of `yunnoh1610/penalty-game-party` at https://yunnoh1610.github.io/penalty-game-party/. Commit and `git push`; check the build with `gh api repos/yunnoh1610/penalty-game-party/pages/builds/latest --jq .status`. Players who keep an old page open must reload. In an online room a mismatched version can show a different mini-game, because unknown game ids fall back to `GAMES[0]`.

## Architecture of index.html

Sections appear in this order, each marked with a `// =====` banner comment.

**Rendering model.** No framework. Each screen is a `showX()` / `viewX()` function that builds an HTML string, calls `render(html)` on `#app`, then wires handlers with `$()`. Every value from users or from the network goes through `esc()`. `render()` also calls `fitScreen()`, which shrinks the CSS variable `--k` (down to 0.4) until the page fits `innerHeight` with no scroll, and adds class `tight` when it has to hide minor labels. Any size that should shrink is written as `calc(Npx * var(--k))`, often inside `max(minPx, …)` to keep touch targets usable. Mini-game screens instead size with `dvh` (e.g. `min(140px, 16dvh)`). If a screen fills content after `render()` (lists drawn by an update function), call `fitScreen()` again afterwards. `render(html, false)` disables fitting.

**Mini-games** live in the `GAMES` array. Each entry is `{ id, icon, color, name, short, higherBetter, desc, run(a) }`. `runMiniGame(game, info, done)` mounts a full-screen `.stage` overlay and passes `run` a sandbox API:
- `a.body` and `a.q()`: the game's DOM root and a query helper.
- `a.on()`, `a.raf(dt => …)` (return `false` to stop), `a.timeout()`, `a.canvas()`: these register automatic cleanup.
- `a.finish(value, label)`: ends the game once.

Ranking compares the numeric `value` using `higherBetter`. `label` is the text shown to players. Points per round are `players - rank + 1` (ties share a rank); a player with no result gets 0. A new game needs only its `GAMES` entry plus CSS (and an icon in `I`). It is auto-enabled for existing users because of the `seen` migration next to `settings`.

**Settings** (`settings` object, persisted as `partySettings`): players, rounds, mode (`lowest`/`highest`), penalties, games. `settingsHTML()` + `bindSettings(cfg, onChange, root)` render the shared panels used by the setup screen and the host's settings sheet. Penalties are edited in `openPenaltySheet()`.

**One-phone flow** keeps state in the global `G`: `showRoundIntro → showPass` (countdown happens inside the pass screen) `→ runMiniGame → showTurnResult →` (next player) `→ showRoundResult →` (next round) `→ showFinal`.

**Online flow** keeps state in the global `ON`:
- **Transport**: a public MQTT broker (`wss://broker.hivemq.com:8884/mqtt`, mqtt.js loaded from unpkg only when needed). There is no backend of our own.
- **Topics**: `pgparty-yn/v1/<CODE>/state` is the full game state, published by the host as a **retained** message, so late joiners and reloads get it immediately. `.../host` carries guest → host messages (`join`, `leave`, `ping`, `result`).
- **The host is authoritative.** It mutates `ON.state` in `host*()` functions and calls `hostPublish()`, which publishes and re-renders. Guests only render what they receive and send messages to the host.
- **Reload recovery**: if a received state has `hostId === MY_ID`, that device becomes host again (`becomeHost`). Closing a room publishes an empty retained message.
- **Re-rendering**: `renderOnline()` builds a key from phase, round, host flag and local sub-state. It re-renders the whole screen only when the key changes; otherwise it calls the screen's `ON.update(state)`. This keeps an in-progress countdown or a host's open settings from being wiped by incoming updates.

## Design rules

The look is a toned-down "네온 아케이드" (game-show night). The chrome stays quiet; color lives in the roulette, the player's name on the pass screen, and inside the mini-games. Keep to it:
- **Colors**: CSS variables in `:root`. Ink neutrals for surfaces (`--void #0c0b12`, `--panel`, `--raise`, `--deep`), hairline borders (`--line`, `--line2`), three text roles (`--text`, `--sub`, `--muted`). One accent, pink `--pink #ff4fa8`, for the primary action, the current round and focus. `--gold` only for first place, `--red` only for penalty danger and errors. Selected options use an off-white fill (`--text`) with dark text, not a color.
- **Fonts** (Google Fonts): Black Han Sans for titles and big numbers, IBM Plex Sans KR for everything else. Labels are Korean in sentence form, no uppercase English pixel labels.
- **Shapes**: 1px hairline borders, radius by size (tags 4–6, buttons and inputs 10–12, cards 16). No glows, text-shadows or scanlines; depth comes from surface steps.
- **Motion**: one curve `--ease`. No looping animations on idle UI; only feedback (press, countdown pop, shake on error) and the result reveal.
- **No emoji in the UI.** Icons are inline stroke SVGs from the `I` map rendered with `svg()`, stroke 1.5–2. Players are identified by color (`PC`), shown as small squares next to names.
- **Copy**: no exclamation marks on buttons, labels or descriptions.
