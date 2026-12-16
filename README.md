![Sea Serpent](assets/banner.svg)

**▶ [Play free](https://games.sensicode99.com/sea-serpent/)** · 📱 Mobile ready · [MIT License](LICENSE) · [All SensiCode99 games](https://games.sensicode99.com)

# 🐍 Sea Serpent

**The classic snake, rebuilt for the boardwalk.**

An original grid-snake game in a single HTML file — vanilla JavaScript +
canvas, zero dependencies, zero external assets. Named for the old
boardwalk coaster, it keeps the exact Nokia-era rules that made snake
addicting — eat to grow, speed creeps up, walls and your own tail end
it, and the high score is the whole game — then rebuilds everything
around them: the serpent *glides* instead of jumping tile to tile, and
the arena glows like pier lights on dark water. No downloads, no
sign-ups: just open `index.html` in a browser and ride.

Play it live (with its sister games) at
**[games.sensicode99.com](https://games.sensicode99.com)**

## How to play

- 🐍 Your serpent **steps cell to cell** on a 21×21 grid, faster and
  faster the more it eats — but it renders as one smooth, glowing
  glide, with eyes that watch where it's going.
- 🔆 Eat **energy orbs** to grow and score. Quick consecutive eats
  build a **combo multiplier** (up to ×5) — the Nokia addiction loop,
  tuned.
- 🪰 Every 4th orb summons a **golden firefly** worth big points —
  but it only stays a few seconds, and its ring shows the countdown.
  Greed vs. safety, every time.
- 💀 In **Arcade Mode** the walls end the ride, classic style. In
  **Chill Mode** you wrap around the edges instead.
- 🎨 Three arenas unlock by best score: **Midnight Pier** (open),
  **Sunset Dunes** (best 300+), **Deep Reef** (best 800+).
- 🏆 Your best score is saved in the browser and seeded to the studio
  hub. Beat it and you get the full **NEW BEST!** treatment. Top runs
  can claim a spot on the global Top 10 board.

## Controls

| Action | Desktop | Mobile |
|---|---|---|
| Steer | Arrow keys or WASD | Swipe, or the on-screen D-pad |
| Start / restart | Enter or Space · **R** restarts instantly | Tap the button |
| Pause | P or Esc | ⏸ button |
| Mute | M | 🔊 button |

Turns are buffered — queue a quick left-then-up and the serpent takes
both corners cleanly. 180° turns are ignored, never punished.

## Tech

- One self-contained `index.html` (~41 KB). Canvas rendering with
  interpolated movement over a fixed grid tick, particle bursts,
  squash-and-stretch eats, and a soft bonus pulse — all glow kept
  gentle, no strobing, easy on the eyes.
- Sound is 100% synthesized WebAudio — tiny eat blips, a bonus
  arpeggio, a NEW BEST jingle. No audio files, nothing bass-heavy.
- Music is a **generative pier-at-night loop**, synthesized live the
  same way: breathing chord pads and a soft root-and-fifth bass run
  through a four-chord progression unique to each arena (Midnight
  Pier drifts in A minor, Sunset Dunes warms up in D major, Deep
  Reef sinks into E minor), while a sparse echoing pluck melody is
  re-picked every ~35-second cycle so it never repeats note-for-note.
  The water itself is alive too — plankton motes drift up through
  the light and the pier-light shimmer moves slowly across the
  board. **M** / 🔊 mutes music and sound together.
- Plays and times are counted anonymously — no accounts, no tracking.
  Leaderboard names are typed in by the players themselves.
- Works on desktop and mobile (swipe + D-pad, responsive canvas), and
  fully offline from `file://` — the stats tracker is fire-and-forget
  and never blocks the game.

## License

MIT — see [LICENSE](LICENSE). Fork it, remix it, beat Rich's high
score. Built something better with your AI? Open a pull request.
