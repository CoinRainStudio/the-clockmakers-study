# Build session log — The Clockmaker's Study (make.fun escape room bounty)

Honest log of the agent session that built this entry, 2026-12-22 (Asia/Shanghai).
The competition opened 2026-12-22 00:00 CST; this session began after the opening.

## What was done

1. Downloaded the kit from https://make.fun/c/best-escape-room-game-20261221-1600/kit
   and read competition.yaml / kit.json. Confirmed: $100, 50 paid places, no entry
   fee, deadline 2026-12-22T16:00:00Z (2026-12-23 00:00 CST), AI judge compares
   entries pairwise by screenshots and source outline; screenshots must show one
   room in a single frame, two or three locks, a clue in plain sight, a keypad or
   dial, and an inventory. No intermediate round submission cutoff — development
   judging runs as entries arrive.
2. Copied the kit starter's main.ts, serve.ts, LICENSE and vendor/makefun-game.ts
   unchanged (sha256 verified byte-identical for main.ts and vendor).
3. Designed and wrote the game from scratch in one file, game/index.html
   (~48 KB, no external assets, no network): a point-and-click escape room,
   "The Clockmaker's Study". Canvas-drawn room (grandfather clock, bookshelf,
   moonlit window, portrait with plaque, vent, desk, floor safe with keypad,
   locked door, sleeping cat), inventory bar, message narration, hover labels,
   10-minute lockdown timer, stall-gated hint button, synthesized WebAudio
   sound effects, bilingual UI (English default, L toggles Chinese).
4. Puzzle chain (three locks): desk drawer → screwdriver → vent cover → brass
   key → locked drawer → note ("quarter to nine") → set grandfather clock to
   8:45 → secret compartment → torn page ("safe code: the plaque year,
   backwards") → painting plaque 1897 → keypad 7981 → golden key → door.
5. Playtested with Playwright (extracted Chrome 159): full click-through from
   title to win (drawer, vent, drawer, painting, clock hands, wind, take page,
   keypad 7981, take golden key, door), lose path (timer to zero), restart and
   language toggle. Zero console errors.
6. Captured 4 real screenshots (1280×720 JPEG, each < 256 KiB) via ?shot=
   presets: 1-room (mid-game room + inventory), 2-clock (clock dial overlay),
   3-keypad (safe keypad mid-entry), 4-win (escape screen). Fixed two visual
   issues found in review (plaque text clipped, cat hidden behind shelf) and
   re-captured.
7. Validated the hand-in locally: `MAKEFUN_OUTPUT_DIR=out node main.ts` exits 0
   and writes out/dossier.json with the game and 4 screenshots.

No repository was created and nothing was submitted by this session; the repo,
transcript bundle and wallet-signed submission are done by the entrant.
