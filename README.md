# When the Mountain Calls

[![make.fun · u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890](https://make.fun/badge/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890.svg)](https://make.fun/bounty/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890)
[![rank](https://make.fun/badge/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890/xiaobaiguyu/mountain-calls/rank.svg)](https://make.fun/bounty/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890)
[![reward](https://make.fun/badge/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890/xiaobaiguyu/mountain-calls/reward.svg)](https://make.fun/bounty/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890)

**A seeded ASCII roguelike where every enemy telegraphs its next move,
and the mountain rewrites the trail when you turn back.**

One @ adventurer crosses a seeded mountain pass of nine connected
regions — Trailhead, Pinewood, Riverford, Dark Hollow, the Ruined
Shrine, Scree Slope, Summit Shrine, Wolf Ridge and the Icefall — one
keyboard turn at a time. Each seed sets a single quest: recover the
Sun Bell, break the black stone's curse, or drive out the old beast.
A standing stone at the trailhead tells the true clue. The gear you
find opens the way, and when the quest is done the pass changes behind
you: avalanche on Wolf Ridge, the river frozen over, a storm rising.
Getting there is half the game. Getting home is the other half.

## The tactical core

- **Every enemy shows its intent.** Wolves lunge on a telegraphed
  cooldown (watch for the red `!`), wraiths drift in but shrink from
  lantern-light and salt, thief goats eye your food pack, the pass
  bear holds the ridge. No invisible deaths: the side panel names
  each nearby creature and what it will do next.
- **Gear is route-planning.** The climbing rope scales `^` cliff
  bands, crampons bite `*` ice that otherwise slides you, the storm
  lantern lights the Dark Hollow, the wind cloak holds you against
  the return-leg storm, the shrine bell scatters packs, herbs mend.
- **The shrine makes you choose.** At the Ruined Shrine two gifts
  wait — the gear your quest needs, or the ice axe. Stand on one and
  press G; the other fades. Tactical choice, not loot vacuum.
- **Terrain fights both ways.** Ice slides, scree slips, the river
  forces the bridge — until it freezes on the way home and the
  bridge is gone but the ice crossing opens.
- **Death ends the run.** HP or hunger at zero and the mountain keeps
  you; R retries the same seed, `?seed=word` deals a new mountain
  with a new quest.

## Play

Open `game/index.html` in a desktop browser (offline, no assets), or
serve the folder: `npx serve game`.

Move with arrows / WASD / vi-keys, bump a foe to fight, `.` waits,
`G` takes a shrine gift, `E` eats herbs, `B` rings the bell, `R`
restarts the seed.

Verified headlessly: a pathfinding bot played eight seeds end to end —
clue, gear, shrine choice, summit quest, changed pass, home — all
winnable, zero page errors.

## Layout

- `game/index.html` — the whole game: seeded generation, turn engine,
  enemy intent AI, canvas ASCII rendering, synthesized bleeps
- `main.ts` — hands `game/` + `screenshots/` to the grader with a dossier
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged
