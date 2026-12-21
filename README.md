# The Clockmaker's Study

![make.fun](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)
![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/sunran100-f/clockmakers-study-escape-room/rank.svg)
![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/sunran100-f/clockmakers-study-escape-room/reward.svg)
[make.fun bounty](https://make.fun/bounty/best-escape-room-game-20261221-1600)

An original one-room escape game that plays offline in a desktop browser
from static files. No network requests, no dependencies, no build step —
one HTML file.

You wake at a clockmaker's desk. The door is chained with **three locks**
— brass, silver, iron — and everything you need is in this single frame:
a bookshelf, a clock stopped at 7:25, a stained-glass window (sun, moon,
star), a circled calendar day, a desk with a locked drawer, a keypad
safe, a brass orrery with three symbol dials, and a fern with freshly
turned soil. Every clue is hidden in plain sight.

## Play

Open `game/index.html` in a desktop browser. That is all.

- **Mouse** — click anything that catches your eye; hover names it
- **Keyboard** — digits type on the safe keypad, **H** hint, **R**
  restart, **Esc** closes a panel, Tab + Enter reaches every hotspot
- The inventory, objective, timer, move count and lock state stay on
  screen the whole game

## The chain (spoiler-light)

1. Something is buried where the soil is fresh → brass key → desk drawer
2. The drawer holds a gear and a torn note; the note points at the
   clock's minute hand and the calendar day → four-digit keypad code →
   silver key
3. The gear wakes the orrery; its dials must match the stained-glass
   window, left to right, top to bottom → iron key
4. Three keys, three locks, evening air

Wrong codes buzz, loose dials spin, hints always point at the next real
step, and escaping earns a time, a move count and a rank. All art is
hand-drawn SVG in the one file; all sound is synthesized with WebAudio.

## Layout

- `game/index.html` — the complete game, one static file
- `screenshots/` — captures of the game's own rendering
- `main.ts` — Node 22 entry that copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json`

## License

MIT — see `LICENSE`.
