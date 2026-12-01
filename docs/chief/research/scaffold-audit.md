# Scaffold audit: 2D feel-test (version a)
Verdict: yes, usable. ~1000 lines, small gaps. Godot 4.7.2 at /opt/homebrew/bin/godot.
Run: `--import` clean (no errors). Smoke test prints `smoke test passed`. Smoke only loads Main.tscn (menu) for 10 frames; GameWorld never exercised headless.

## 1. What works (code reading; no headless gameplay test exists)
| Feature | Status | Where |
|---|---|---|
| Spawn monster | WORKS | GameWorld.gd:127-133 |
| Move L/R, facing, sprite flip | WORKS | MonsterBase.gd:76-80, PlayerMonster.gd:17-19 |
| Jump + gravity | WORKS | MonsterBase.gd:60-66,86-90 |
| Climb (jump near wall via rays, W/S, jump off) | PARTIAL: only exits by jump; no auto-release at roof/ground | PlayerMonster.gd:21-35,46; MonsterBase.gd:82-96 |
| Punch L/R | WORKS (instant shape query, no anim/FX) | MonsterBase.gd:100-126 |
| Punch up | WORKS, duplicates hit code | PlayerMonster.gd:50-76 |
| Building damage + tint states | WORKS | Building.gd:37-68 |
| Building collapse | PARTIAL: disable collider, fade 0.6s, free; no debris/shake | Building.gd:71-80 |
| City generation (10 random buildings, ground) | WORKS | GameWorld.gd:81-122 |
| Soldier spawn (every 6s, +-280px) | WORKS, unbounded count | GameWorld.gd:147-163 |
| Soldier AI walk/shoot | PARTIAL: hitscan, no projectile/visual feedback, damage even through buildings | Soldier.gd:11-32 |
| Enemy takes damage/dies | WORKS | EnemyBase.gd:37-48 |
| HUD: score, HP, city # | WORKS (3 text labels) | GameWorld.gd:168-177, GameWorld.tscn:16-32 |
| City complete | PARTIAL: fires when all 10 buildings gone, 2s wait, reload scene | GameWorld.gd:182-192 |
| Player death | PARTIAL: HP 0 -> game_over -> menu after 1.5s; player still controllable, soldiers keep shooting meanwhile | MonsterBase.gd:136-147, GameManager.gd:22-29 |
| Backdrop / camera follow | WORKS; camera has no limits | GameWorld.gd:48-71,138-142 |
| Menu -> start | WORKS | Main.gd:44, GameManager.gd:11-15 |

## 2. Gaps for a playable one-city feel test
- Destruction %: track total building HP (or count) and clear at threshold (e.g. 80-100%); show % on HUD. Today: count only, all-10 required (GameWorld.gd:182).
- Win/lose screen with restart key; today win = silent reload (:192), lose = bounce to menu (GameManager:29).
- Freeze input/spawns on death and clear.
- Hit feel (all missing): punch swing visual, hit flash, screenshake, debris, hitstop, soldier bullet visual.
- Soldier cap / pacing; soldier attack telegraph.
- Climb auto-exit at building top; jump-onto-roof check.
- Headless gameplay test: load GameWorld, force-damage all buildings, assert clear; assert death path. Smoke test doesn't cover it.
- Goal for feel test: skip menu, boot straight into GameWorld (needs RunManager.begin_run).

## 3. Strip / rename
- P2 bindings: InputMapper.gd:4,11,22-30 (+ `_setup_player_actions` param); PlayerMonster.gd:4,6 (`player_index`), :81-86 (`_suffix`, `_a`) and every `_a(...)` call (:14-43).
- `george`: RunManager.gd:5; MetaProgression.gd:7. No `.tres`/scene uses it. MonsterData.gd is unused.
- Other Rampage-ish names: none found in scripts/scenes (grep george/ralph/lizzie/rampage). Rampage-faithful mechanics (climb, punch L/R/up, soldiers) are genre-level; mechanics not names. Comment "helicopters, windows" PlayerMonster.gd:51.
- Menu text "ROGUE KAIJU", "Coins", "UPGRADES" (Main.gd) are placeholders.

## 4. Dead weight for a feel test (list only)
- MetaProgression.gd (87 lines, autoload; also called in MonsterBase._apply_meta_stats :51-55 and GameManager.game_over :25)
- RunManager.gd (autoload; score, city index, upgrades list, results; used by Building.gd:75, EnemyBase.gd:46, GameWorld.gd:41,169,189)
- GameManager.gd state machine / scene routing
- scripts/resources/MonsterData.gd, UpgradeData.gd (unreferenced)
- Main.gd menu, UPGRADES button stub, coins label
- `# TODO` upgrade selection GameWorld.gd:190
- Autoload coupling means removing meta/run needs edits in Building, EnemyBase, MonsterBase, GameWorld.
