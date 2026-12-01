# View styles for the feel test (2D / 2.5D / 3D)

Researched 2026-11-19. Godot docs are the "stable" (4.7) pages. Kenney license read from each pack page.

## 1. Approaches
- **(a) Flat 2D side view.** Nodes: CharacterBody2D, Sprite2D/AnimatedSprite2D (https://docs.godotengine.org/en/stable/tutorials/2d/2d_sprite_animation.html). No depth handling needed.
- **(b1) 2.5D via 2D + fake depth lanes.** Lanes = Y positions. Set `y_sort_enabled` on the parent: children with higher Y draw in front. Siblings only sort against each other at the same `z_index` (https://docs.godotengine.org/en/stable/classes/class_canvasitem.html). The monster moves in X and in Y, clamped to the lane range. Lane overlap for hit tests is a custom rule, e.g. a Y-distance check or per-lane collision layers (design suggestion, not from docs). Cheapest option; reuses the 2D assets from (a).
- **(b2) 2.5D via 3D + Sprite3D billboards.** 2D art on Sprite3D (inherits SpriteBase3D). `billboard` is a `BillboardMode` property, default 0 (https://docs.godotengine.org/en/stable/classes/class_spritebase3d.html). The enum values are defined under BaseMaterial3D (https://docs.godotengine.org/en/stable/classes/class_basematerial3d.html#enum-basematerial3d-billboardmode); I did NOT read the values, UNVERIFIED. Real Z depth and lighting, but sprites need billboard or fixed-angle care. Shadows may render wrong with several cameras and shadows on (SpriteBase3D page).
- **(b3) 2.5D via 3D models + side camera.** Camera3D supports `PROJECTION_ORTHOGONAL`, with `size` setting the view (https://docs.godotengine.org/en/stable/classes/class_camera3d.html). Place the camera on the side, lock the monster's movement to a few Z lanes. This is the same scene as (c) with a locked camera and lanes, so (b3) and (c) share most work.
- **(c) Low-poly 3D.** Free camera or follow camera, CharacterBody3D, MeshInstance3D. Standard 3D (https://docs.godotengine.org/en/stable/classes/class_camera3d.html).

Suggested mapping: (a) = 2D with no lanes, (b) = b1 (cheap) or b3 (if you also want (c)), (c) = 3D. Judgment, not sourced.

## 2. Destructible buildings
- **2D:** swap the sprite/frame by HP. Use AnimatedSprite2D frames, e.g. intact -> cracked -> rubble (https://docs.godotengine.org/en/stable/tutorials/2d/2d_sprite_animation.html). On the final hit, spawn a few small RigidBody2D debris chunks, which are physics-simulated (https://docs.godotengine.org/en/stable/classes/class_rigidbody2d.html). Simplest: frame swap plus a particle puff.
- **3D:** swap the mesh for a damaged/rubble model by HP, or hide the building and spawn pre-cut chunk scenes as RigidBody3D (https://docs.godotengine.org/en/stable/classes/class_rigidbody3d.html). Pre-fractured chunks are simplest. Runtime fracturing is overkill for a feel test (opinion).
- Kenney city packs ship intact buildings only, as far as I know. Damaged/rubble variants are UNVERIFIED, since the pack pages do not itemize models. Chunks would be made from primitives or sliced boxes.

## 3. CC0 packs (all license lines read on the Kenney page)
| Pack | Dim | Fits | URL | License |
|---|---|---|---|---|
| City Kit (Commercial), 50 files, skyscrapers/buildings | 3D | (b3)/(c) buildings | https://kenney.nl/assets/city-kit-commercial | CC0 |
| City Kit (Suburban), 40 files | 3D | (b3)/(c) small buildings | https://kenney.nl/assets/city-kit-suburban | CC0 |
| City Kit (Roads), 90 files | 3D | (b3)/(c) ground | https://kenney.nl/assets/city-kit-roads | CC0 |
| Toy Car Kit, 100 files (cars, tracks) | 3D | (c) vehicles | https://kenney.nl/assets/toy-car-kit | CC0 |
| Blocky Characters, 20 files, animated | 3D | (c) soldiers | https://kenney.nl/assets/blocky-characters | CC0 |
| Mini Characters, 40 files | 3D | (c) soldiers/civilians | https://kenney.nl/assets/mini-characters | CC0 |
| Tiny Battle, 190 files, 16x16, tank/vehicle/unit tags | 2D | (a)/(b1) soldiers, vehicles | https://kenney.nl/assets/tiny-battle | CC0 |
| Tiny Town, 130 files, 16x16 | 2D | (a)/(b1) buildings (top-down/tile look, UNVERIFIED side-view fit) | https://kenney.nl/assets/tiny-town | CC0 |
| Pixel Line Platformer, 60 files, 16x16, Godot tag | 2D | (a)/(b1) side-view tiles; building content UNVERIFIED | https://kenney.nl/assets/pixel-line-platformer | CC0 |
| Monster Builder Pack, 170 files | 2D | (a)/(b1)/(b2) monster stand-in; scale is small, so upscale or compose (UNVERIFIED) | https://kenney.nl/assets/monster-builder-pack | CC0 |

## Gaps (UNVERIFIED / not found)
- No 3D giant-monster pack confirmed. Candidates: scale up a Blocky/Mini Character, or a primitive-mesh monster.
- No Kenney pack confirmed as a side-view 2D city skyline. Only a few pack pages were checked. Searching opengameart.org (CC0 filter) was not done.
- WebFetch summaries omit the image contents. Eyeball the previews before committing to a pack.
- The pack pages give no tile/model scale, so relative sizes (monster vs. building) need a test import.
- Record the chosen packs in assets/CREDITS.md (project rule).
