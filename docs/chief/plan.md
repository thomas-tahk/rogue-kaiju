# Plan (drafted 2026-12-01, awaiting his approval)

## Milestones
| # | Name | Done-gate (he does this on his Windows PC) |
|---|---|---|
| M0 | View test | Downloads the build from a GitHub Release, plays the same city in flat 2D, 2.5D and 3D, picks one |
| M1 | One real city | Smashes a city in the chosen view until it's cleared or he dies, with the defense force escalating, and wants another go |
| M2 | First act | Plays act 1 on a route map (City / Event / Lab stops), picks mutations 1-of-3, fights the act boss |
| M3 | Full run | Plays 3 acts incl. rival kaiju fights from start to win or death — the project done-gate minus monster select |
| M4 | Come back for more | Picks from unlocked monsters/starting mutations; wins a run within ~5 tries; harder mode unlocks |

Only M0 is split into issues. Later milestones get re-planned after he plays the previous one.

## M0 issues (branch `m0-view-test`)
| # | Issue | Specialist | Done check | Blocked by |
|---|---|---|---|---|
| 1 | Windows build → GitHub Release: `export_presets.cfg` + Actions workflow exporting a Windows exe on tag and attaching it to a Release | gameplay-engineer | Tag `v0.0.1-test` → workflow green, Release has a zip with the .exe | — |
| 2 | Shared test shell: launcher menu (2D / 2.5D / 3D), shared rules (one city ~10 smashable buildings; clear = every smashable building down, rubble stays; scenery that can't be smashed reads as background/ruins; HUD shows buildings left, death or clear → result screen → back to menu), keyboard + gamepad, strip P2 bindings, rename `george` | gameplay-engineer | Headless test: each menu choice loads its scene; destroying the last smashable building triggers the clear screen | — |
| 3 | 2D version: fix scaffold gaps — controls/soldiers stop on death, collapse throws debris, hit shake, buildings-left counter on HUD | gameplay-engineer | Headless test: punch a building to 0 HP → buildings-left drops by 1; player dies → input ignored, soldiers stop | 2 |
| 4 | Stand-in art: import Kenney CC0 3D city + character kits and 2D packs, plus the monster asset he picks (monsters page); CREDITS.md | game-artist | Assets import headless with no errors; CREDITS.md lists each pack + license URL | — |
| 5 | 2.5D version: 2D art with 3 depth lanes (Y-sort), move between lanes, punch buildings/soldiers in your lane | gameplay-engineer | Headless test: lane switch changes lane; punch only hits same-lane targets; last building down → clear | 2, 4 |
| 6 | 3D version: low-poly city, side-follow camera, walk/jump/climb/punch, building collapse | gameplay-engineer | Headless test: punch a building to 0 HP → it collapses, buildings-left drops by 1; last building down → clear | 2, 4 |
| 7 | Release v0.1 + "what to try" list | qa-engineer | Plays each version headless start→clear and start→death; Release exists with the exe | 1, 3, 5, 6 |

## Calls made (say so only if you disagree)
- 2.5D = 2D art on depth lanes (not 3D models). He'll judge it by playing M0.
- Monster = a real asset he picks from the monsters page (his call 2026-12-01: no shapes-in-code).
- City clears when every smashable building is down; no hidden % threshold (his call 2026-12-01).
- Throwaway: whichever views lose get deleted after M0.
- No project specialist yet; added if M1 shows a repeated mistake.
