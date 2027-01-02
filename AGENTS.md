# Pocket Hearth free models: guide for AI coding agents

138 CC0 models as GLB, textures inside. No key, no login. Free for any use, also in public repositories.

## Get a model
- Direct link: `https://raw.githubusercontent.com/unxsist/pocket-hearth-free-models/main/models/<world>/<name>.glb`
- For a website: `https://cdn.jsdelivr.net/gh/unxsist/pocket-hearth-free-models@main/models/<world>/<name>.glb`
- Everything: `git clone --depth 1 https://github.com/unxsist/pocket-hearth-free-models`

For a finished game, copy the files you use into the project instead of loading them from GitHub.

## Find a model
`https://raw.githubusercontent.com/unxsist/pocket-hearth-free-models/main/catalog.json` has one model per line: `name`, `world`, `style`, `category`, `size` [x, y, z] in metres, `min` / `max` (bounds around the origin), `triangles`, `rigged`,
`animations` (exact clip names and seconds), `parts` (nodes that move or can be hidden), `props` (things a character holds), `colliders` (boxes, left out when a model has none), sometimes `light` (offset, colour and
range for a point light), `url`.

```sh
curl -s https://raw.githubusercontent.com/unxsist/pocket-hearth-free-models/main/catalog.json | grep '"world": "dungeon"'
```

All names, per world:
- **cozy-farm** (low-poly storybook, 20): chicken_coop, pumpkin_stage1, pumpkin_stage2, pumpkin_stage3, pumpkin, tile_grass, tile_path, tile_soil_tilled, scarecrow, watering_can, crate_pumpkin, fence_picket_post, fence_picket, fence_picket_gate, tree_apple, bush_hydrangea, market_stall_red, wheelbarrow, chicken, farmer_woman
- **cafe** (low-poly storybook, 17): donut_strawberry, croissant_plate, wall_cafe, wall_cafe_window, floor_checker, counter, espresso_machine, cupcake_vanilla, cake_strawberry, pancakes, latte_rosetta, boba_milk_tea, table_round, chair_cafe, lamp_pendant, plant_monstera, barista
- **dungeon** (low-poly storybook, 20): potion_health, chest_common, coin_pile_small, sword_steel, skull, banner_red, barrel, crate, pot_round, floor_flagstone, floor_mossy, wall, wall_doorway, wall_corner, torch_wall, candles, mushroom_glow_blue, door_wood, slime_green, hero_knight
- **cyberpunk** (voxel, 20): road_straight, side_kerb, wall_brick_window, wall_brick_balcony, ground_shop, ground_shutter, neon_cat, blade_ramen, vending_zipzap, street_lamp, lantern_post, crate_stack, barrel_toxic, car_taxi, hoverbike, drone_camera, bld_noodle_stall, hero_runner, civ_punk, jackal_slasher
- **space** (voxel, 21): base_airlock, base_dome, base_landing_pad, base_turret_gun, base_light, cargo_crate, ally_interceptor, desert_tile_a, desert_tile_b, desert_crater, desert_rock_medium, desert_mesa, crystal_blue_large, cactus_tall, rover_explorer, hover_bike, marine, astronaut, repair_bot, creature_hopper, mech_scout
- **factory** (low-poly storybook, 20): belt_brass_straight, belt_brass_curve_left, belt_brass_curve_right, wall_brick, wall_brick_window, wall_brick_corner, floor_checker, sign_berry, clock_wall, tree_round, plant_pot, jam_berry, berries_strawberry, crate_jam, jam_cooker, supply_box, delivery_hatch, gear_large, engineer, robot_picker
- **kingdom** (low-poly storybook, 20): house_1, house_2, windmill_2, watchtower_1, td_archer_1, tree_round, tree_pine, wood_big, hex_grass, hex_meadow, hex_coast_side, hex_road_end, hex_road_straight, hex_road_curve, hex_mountain, hex_forest, hex_field_ripe, worker, swordsman, sheep

Don't mix the low-poly and the voxel worlds in one scene: they are two different styles. Farm, café and dungeon match each other. Never invent a file name.

## Rules
1. **1 unit = 1 metre.** Don't rescale models: within a world they already match.
2. **Y is up, the front faces +Z.** three.js: `object.lookAt(target)` is right. Godot: `look_at(target, Vector3.UP, true)`.
3. **y = 0 is the ground** for most models. Ground tiles have their top at y = 0 and go down from there. To stand a prop on a table, use the table's `max[1]`.
4. **Clip names differ per model:** take them from `animations`. Clips play in place, so move the object in code. `speed_mps` is the ground speed that fits the
   clip; moving faster, play it at `speed / speed_mps`. In Godot, switch looping on for every clip that should repeat.
5. **`props` are all visible at first.** Hide what doesn't fit the clip: `farmer_woman_Prop_Hoe` belongs to Work, `farmer_woman_Prop_Crate` to Carry, `barista_Prop_Tray` to
   CarryTray and CarryIdle, `barista_Prop_Cup` to SitDrink. The knight and the runner keep their weapons.
6. **Clone rigged models with `SkeletonUtils.clone`** in three.js, not with `object.clone()`.
7. **No collision shapes in the files:** make boxes from `colliders`. Rigged characters have none: give them a capsule.
8. **Light:** the materials are matt. Use a directional light plus a hemisphere or environment light. The dungeon and the city need point lights at torches
   and signs: see `light` in the catalogue and `lights` in the example scenes.
9. **Wall torches and banners** in the dungeon hang 0.24 m from the middle of the wall towards the room, torches at y = 1.85.

## Grid sizes
- cozy-farm: 1 x 1 m tiles, fences on tile edges
- cafe and dungeon: 2 m grid, walls 2 m wide and 3 m high. Café floors and dungeon floors are 2 x 2 m
- cyberpunk: road 8 x 8 m, pavement 4 x 4 m, wall panels 4 m wide
- space: terrain tiles 8 x 8 m, base modules on a 4 m grid

## Example scenes
`examples/<world>.json`: a finished scene as a list of `model`, `pos`, `rot_y` (degrees around +Y) and `clip`. Place every row to get the complete scene.

**`index.html` is a complete small three.js scene to copy from**, with instancing, a walking character, props, clip speed, collisions and a follow camera. Run `python3 -m http.server 8000` in
this folder and open `http://localhost:8000`.

## If you need more than these
Each world is a selection from a larger pack in the same style, with the same names and scale, so you can swap later without rework:

| World | Free here | Full pack | Models | What it is |
|---|---|---|---|---|
| Cozy farm | 20 | [Cozy Farm Kit](https://pocket-heart.itch.io/cozy-farm-kit) | 471 | a storybook farm and village with villagers, animals, fishing, festivals and a playable farming game |
| Café and bakery | 17 | [Maple & Mocha: Cozy Café Kit](https://pocket-heart.itch.io/maple-mocha-cafe-kit) | 473 | a cozy café and bakery with food, equipment, staff, guests and a playable café game |
| Fantasy dungeon | 20 | [Gloomhollow: Storybook Dungeon Kit](https://pocket-heart.itch.io/gloomhollow) | 309 | a modular storybook dungeon with heroes, monsters, traps, loot and a playable dungeon crawler |
| Cyberpunk city | 20 | [Nightwire: Voxel Cyberpunk City](https://pocket-heart.itch.io/nightwire) | 377 | a neon voxel city with buildings, vehicles, characters and a playable arcade game |
| Space and sci-fi | 21 | [Voxel Space Armada](https://pocket-heart.itch.io/voxel-space-armada) | 371 | voxel spaceships, aliens, stations, planets and mechs, with a playable arcade shooter |
| Factory and automation | 20 | [Cogberry: Cozy Factory Automation Kit](https://pocket-heart.itch.io/cogberry) | 490 | a cozy factory with belts, pipes, machines, trains, workers and a playable automation game |
| Hexagon kingdom | 20 | [Crownacre: Kingdom Builder Kit](https://pocket-heart.itch.io/crownacre) | 460 | a tiny hexagon kingdom with buildings that grow, armies, towers, dragons and a playable strategy game |
