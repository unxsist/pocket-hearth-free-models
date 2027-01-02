# 138 free 3D game models (GLB, CC0)

![Five example scenes made with the free models](cover.jpg)

Game-ready low-poly and voxel models for three.js, Babylon.js, React Three Fiber, Godot, Unity, Unreal and Blender. A farm, a café, a dungeon, a cyberpunk street
and a desert planet: every world comes with matching pieces, characters and an example scene.

- **CC0:** use them for anything, also commercially. No credit, no account, no API key.
- **One GLB per model** with its textures inside, most of them under 200 kB.
- **18 rigged characters and creatures** with named animations, plus doors, lids and wheels that move.
- **One scale:** 1 unit = 1 metre, Y up, fronts face +Z, origin on the ground.
- **Look first:** turn every model around in 3D and play its animations on [pockethearth.dev](https://pockethearth.dev/free-3d-models/).
- **Made for AI coding agents too:** [`AGENTS.md`](AGENTS.md) explains the rules, [`catalog.json`](catalog.json) has the size and direct link of every model, plus its animations and collision boxes where it has them.

## Use one right now
```
https://raw.githubusercontent.com/unxsist/pocket-hearth-free-models/main/models/dungeon/hero_knight.glb
https://cdn.jsdelivr.net/gh/unxsist/pocket-hearth-free-models@main/models/dungeon/hero_knight.glb      (CDN, for websites)
```

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
const gltf = await new GLTFLoader().loadAsync('https://cdn.jsdelivr.net/gh/unxsist/pocket-hearth-free-models@main/models/dungeon/hero_knight.glb');
scene.add(gltf.scene);
```

Or take everything and walk around in the five example scenes (WASD):

```sh
git clone --depth 1 https://github.com/unxsist/pocket-hearth-free-models && cd pocket-hearth-free-models
python3 -m http.server 8000      # then open http://localhost:8000
```
That page is one [`index.html`](index.html) with plain three.js, free to copy.

**With an AI coding agent** (Claude Code, Codex, Cursor and others), say: *"Use the models from https://github.com/unxsist/pocket-hearth-free-models and read its AGENTS.md first."*

## The models

### Cozy farm (20 models, low-poly storybook)
Example scene: [`examples/cozy-farm.json`](examples/cozy-farm.json). The full pack is the [Cozy Farm Kit](https://pocket-heart.itch.io/cozy-farm-kit): 471 models.

| | Model | Size (m) | Triangles | Animations |
|---|---|---|---|---|
| <img src="previews/chicken_coop.png" width="72" alt="chicken coop"> | [`chicken_coop`](models/cozy-farm/chicken_coop.glb) | 2.56 × 2.40 × 2.68 | 3,324 | hatch_Open, lid_OpenLid |
| <img src="previews/pumpkin_stage1.png" width="72" alt="pumpkin stage1"> | [`pumpkin_stage1`](models/cozy-farm/pumpkin_stage1.glb) | 0.18 × 0.14 × 0.17 | 150 | - |
| <img src="previews/pumpkin_stage2.png" width="72" alt="pumpkin stage2"> | [`pumpkin_stage2`](models/cozy-farm/pumpkin_stage2.glb) | 0.77 × 0.27 × 0.73 | 394 | - |
| <img src="previews/pumpkin_stage3.png" width="72" alt="pumpkin stage3"> | [`pumpkin_stage3`](models/cozy-farm/pumpkin_stage3.glb) | 0.90 × 0.47 × 0.88 | 498 | - |
| <img src="previews/pumpkin.png" width="72" alt="pumpkin"> | [`pumpkin`](models/cozy-farm/pumpkin.glb) | 0.52 × 0.36 × 0.52 | 148 | - |
| <img src="previews/tile_grass.png" width="72" alt="tile grass"> | [`tile_grass`](models/cozy-farm/tile_grass.glb) | 1.00 × 0.28 × 1.00 | 222 | - |
| <img src="previews/tile_path.png" width="72" alt="tile path"> | [`tile_path`](models/cozy-farm/tile_path.glb) | 1.00 × 0.26 × 1.00 | 222 | - |
| <img src="previews/tile_soil_tilled.png" width="72" alt="tile soil tilled"> | [`tile_soil_tilled`](models/cozy-farm/tile_soil_tilled.glb) | 1.00 × 0.25 × 1.00 | 120 | - |
| <img src="previews/scarecrow.png" width="72" alt="scarecrow"> | [`scarecrow`](models/cozy-farm/scarecrow.glb) | 1.28 × 1.98 × 0.61 | 1,102 | - |
| <img src="previews/watering_can.png" width="72" alt="watering can"> | [`watering_can`](models/cozy-farm/watering_can.glb) | 0.66 × 0.37 × 0.27 | 368 | - |
| <img src="previews/crate_pumpkin.png" width="72" alt="crate pumpkin"> | [`crate_pumpkin`](models/cozy-farm/crate_pumpkin.glb) | 0.75 × 0.57 × 0.56 | 2,924 | - |
| <img src="previews/fence_picket_post.png" width="72" alt="fence picket post"> | [`fence_picket_post`](models/cozy-farm/fence_picket_post.glb) | 0.12 × 0.86 × 0.12 | 122 | - |
| <img src="previews/fence_picket.png" width="72" alt="fence picket"> | [`fence_picket`](models/cozy-farm/fence_picket.glb) | 1.04 × 0.86 × 0.12 | 1,018 | - |
| <img src="previews/fence_picket_gate.png" width="72" alt="fence picket gate"> | [`fence_picket_gate`](models/cozy-farm/fence_picket_gate.glb) | 0.98 × 0.86 × 0.12 | 1,038 | leaf_Open |
| <img src="previews/tree_apple.png" width="72" alt="tree apple"> | [`tree_apple`](models/cozy-farm/tree_apple.glb) | 2.80 × 3.52 × 2.93 | 2,244 | - |
| <img src="previews/bush_hydrangea.png" width="72" alt="bush hydrangea"> | [`bush_hydrangea`](models/cozy-farm/bush_hydrangea.glb) | 1.29 × 0.75 × 1.04 | 1,040 | - |
| <img src="previews/market_stall_red.png" width="72" alt="market stall red"> | [`market_stall_red`](models/cozy-farm/market_stall_red.glb) | 2.30 × 2.32 × 1.41 | 4,148 | - |
| <img src="previews/wheelbarrow.png" width="72" alt="wheelbarrow"> | [`wheelbarrow`](models/cozy-farm/wheelbarrow.glb) | 0.66 × 0.68 × 1.65 | 676 | - |
| <img src="previews/chicken.png" width="72" alt="chicken"> | [`chicken`](models/cozy-farm/chicken.glb) | 0.26 × 0.53 × 0.57 | 1,336 | Idle, Walk, Eat, Fly |
| <img src="previews/farmer_woman.png" width="72" alt="farmer woman"> | [`farmer_woman`](models/cozy-farm/farmer_woman.glb) | 1.24 × 1.75 × 0.76 | 5,172 | Idle, Walk, Run, Work, Carry, Wave, Sit |

### Café and bakery (17 models, low-poly storybook)
Example scene: [`examples/cafe.json`](examples/cafe.json). The full pack is the [Maple & Mocha: Cozy Café Kit](https://pocket-heart.itch.io/maple-mocha-cafe-kit): 473 models.

| | Model | Size (m) | Triangles | Animations |
|---|---|---|---|---|
| <img src="previews/donut_strawberry.png" width="72" alt="donut strawberry"> | [`donut_strawberry`](models/cafe/donut_strawberry.glb) | 0.18 × 0.07 × 0.18 | 2,120 | - |
| <img src="previews/croissant_plate.png" width="72" alt="croissant plate"> | [`croissant_plate`](models/cafe/croissant_plate.glb) | 0.24 × 0.07 × 0.24 | 2,170 | - |
| <img src="previews/wall_cafe.png" width="72" alt="wall cafe"> | [`wall_cafe`](models/cafe/wall_cafe.glb) | 2.00 × 3.00 × 0.28 | 576 | - |
| <img src="previews/wall_cafe_window.png" width="72" alt="wall cafe window"> | [`wall_cafe_window`](models/cafe/wall_cafe_window.glb) | 2.00 × 3.00 × 0.46 | 1,440 | - |
| <img src="previews/floor_checker.png" width="72" alt="floor checker"> | [`floor_checker`](models/cafe/floor_checker.glb) | 2.00 × 0.10 × 2.00 | 12 | - |
| <img src="previews/counter.png" width="72" alt="counter"> | [`counter`](models/cafe/counter.glb) | 1.00 × 0.92 × 0.78 | 664 | - |
| <img src="previews/espresso_machine.png" width="72" alt="espresso machine"> | [`espresso_machine`](models/cafe/espresso_machine.glb) | 0.80 × 0.68 × 0.58 | 9,798 | lever_l_Brew, lever_r_Brew |
| <img src="previews/cupcake_vanilla.png" width="72" alt="cupcake vanilla"> | [`cupcake_vanilla`](models/cafe/cupcake_vanilla.glb) | 0.10 × 0.19 × 0.09 | 1,918 | - |
| <img src="previews/cake_strawberry.png" width="72" alt="cake strawberry"> | [`cake_strawberry`](models/cafe/cake_strawberry.glb) | 0.32 × 0.16 × 0.32 | 6,868 | - |
| <img src="previews/pancakes.png" width="72" alt="pancakes"> | [`pancakes`](models/cafe/pancakes.glb) | 0.27 × 0.12 × 0.26 | 3,480 | - |
| <img src="previews/latte_rosetta.png" width="72" alt="latte rosetta"> | [`latte_rosetta`](models/cafe/latte_rosetta.glb) | 0.16 × 0.07 × 0.15 | 1,254 | - |
| <img src="previews/boba_milk_tea.png" width="72" alt="boba milk tea"> | [`boba_milk_tea`](models/cafe/boba_milk_tea.glb) | 0.10 × 0.22 × 0.10 | 2,266 | - |
| <img src="previews/table_round.png" width="72" alt="table round"> | [`table_round`](models/cafe/table_round.glb) | 0.82 × 0.76 × 0.82 | 988 | - |
| <img src="previews/chair_cafe.png" width="72" alt="chair cafe"> | [`chair_cafe`](models/cafe/chair_cafe.glb) | 0.51 × 0.92 × 0.52 | 1,746 | - |
| <img src="previews/lamp_pendant.png" width="72" alt="lamp pendant"> | [`lamp_pendant`](models/cafe/lamp_pendant.glb) | 0.40 × 0.90 × 0.40 | 710 | - |
| <img src="previews/plant_monstera.png" width="72" alt="plant monstera"> | [`plant_monstera`](models/cafe/plant_monstera.glb) | 0.99 × 0.85 × 0.92 | 1,640 | - |
| <img src="previews/barista.png" width="72" alt="barista"> | [`barista`](models/cafe/barista.glb) | 1.25 × 1.74 × 0.54 | 4,632 | Idle, Walk, Run, CarryTray, CarryIdle, Serve, WorkCounter, Sit, SitDrink, SitEat, Wave, Cheer, Impatient |

### Fantasy dungeon (20 models, low-poly storybook)
Example scene: [`examples/dungeon.json`](examples/dungeon.json). The full pack is the [Gloomhollow: Storybook Dungeon Kit](https://pocket-heart.itch.io/gloomhollow): 309 models.

| | Model | Size (m) | Triangles | Animations |
|---|---|---|---|---|
| <img src="previews/potion_health.png" width="72" alt="potion health"> | [`potion_health`](models/dungeon/potion_health.glb) | 0.23 × 0.34 × 0.24 | 620 | - |
| <img src="previews/chest_common.png" width="72" alt="chest common"> | [`chest_common`](models/dungeon/chest_common.glb) | 1.03 × 0.72 × 0.74 | 7,388 | lid_Open |
| <img src="previews/coin_pile_small.png" width="72" alt="coin pile small"> | [`coin_pile_small`](models/dungeon/coin_pile_small.glb) | 0.67 × 0.17 × 0.68 | 1,160 | - |
| <img src="previews/sword_steel.png" width="72" alt="sword steel"> | [`sword_steel`](models/dungeon/sword_steel.glb) | 0.32 × 1.00 × 0.08 | 664 | - |
| <img src="previews/skull.png" width="72" alt="skull"> | [`skull`](models/dungeon/skull.glb) | 0.26 × 0.31 × 0.30 | 388 | - |
| <img src="previews/banner_red.png" width="72" alt="banner red"> | [`banner_red`](models/dungeon/banner_red.glb) | 1.15 × 1.53 × 0.15 | 960 | cloth_Sway |
| <img src="previews/barrel.png" width="72" alt="barrel"> | [`barrel`](models/dungeon/barrel.glb) | 0.71 × 0.80 × 0.71 | 904 | - |
| <img src="previews/crate.png" width="72" alt="crate"> | [`crate`](models/dungeon/crate.glb) | 0.72 × 0.72 × 0.72 | 2,172 | - |
| <img src="previews/pot_round.png" width="72" alt="pot round"> | [`pot_round`](models/dungeon/pot_round.glb) | 0.52 × 0.48 × 0.50 | 602 | - |
| <img src="previews/floor_flagstone.png" width="72" alt="floor flagstone"> | [`floor_flagstone`](models/dungeon/floor_flagstone.glb) | 2.00 × 0.20 × 2.00 | 496 | - |
| <img src="previews/floor_mossy.png" width="72" alt="floor mossy"> | [`floor_mossy`](models/dungeon/floor_mossy.glb) | 2.01 × 0.24 × 2.00 | 1,296 | - |
| <img src="previews/wall.png" width="72" alt="wall"> | [`wall`](models/dungeon/wall.glb) | 2.00 × 3.00 × 0.56 | 628 | - |
| <img src="previews/wall_doorway.png" width="72" alt="wall doorway"> | [`wall_doorway`](models/dungeon/wall_doorway.glb) | 2.00 × 3.00 × 0.57 | 2,444 | - |
| <img src="previews/wall_corner.png" width="72" alt="wall corner"> | [`wall_corner`](models/dungeon/wall_corner.glb) | 0.72 × 3.12 × 0.72 | 984 | - |
| <img src="previews/torch_wall.png" width="72" alt="torch wall"> | [`torch_wall`](models/dungeon/torch_wall.glb) | 0.21 × 1.00 × 0.35 | 818 | flame_Burn |
| <img src="previews/candles.png" width="72" alt="candles"> | [`candles`](models/dungeon/candles.glb) | 0.56 × 0.52 × 0.58 | 1,258 | - |
| <img src="previews/mushroom_glow_blue.png" width="72" alt="mushroom glow blue"> | [`mushroom_glow_blue`](models/dungeon/mushroom_glow_blue.glb) | 0.48 × 0.62 × 0.47 | 508 | - |
| <img src="previews/door_wood.png" width="72" alt="door wood"> | [`door_wood`](models/dungeon/door_wood.glb) | 1.24 × 2.19 × 0.16 | 1,984 | door_Open |
| <img src="previews/slime_green.png" width="72" alt="slime green"> | [`slime_green`](models/dungeon/slime_green.glb) | 1.02 × 0.82 × 1.03 | 2,724 | Idle, Walk, Attack, Hit, Death |
| <img src="previews/hero_knight.png" width="72" alt="hero knight"> | [`hero_knight`](models/dungeon/hero_knight.glb) | 1.40 × 1.78 × 0.70 | 11,548 | Idle, Walk, Run, Attack, Block, Hit, Death, Cheer, Roll, Interact |

### Cyberpunk city (20 models, voxel)
Example scene: [`examples/cyberpunk.json`](examples/cyberpunk.json). The full pack is the [Nightwire: Voxel Cyberpunk City](https://pocket-heart.itch.io/nightwire): 377 models.

| | Model | Size (m) | Triangles | Animations |
|---|---|---|---|---|
| <img src="previews/road_straight.png" width="72" alt="road straight"> | [`road_straight`](models/cyberpunk/road_straight.glb) | 8.00 × 0.38 × 8.00 | 310 | - |
| <img src="previews/side_kerb.png" width="72" alt="side kerb"> | [`side_kerb`](models/cyberpunk/side_kerb.glb) | 4.00 × 0.50 × 4.00 | 146 | - |
| <img src="previews/wall_brick_window.png" width="72" alt="wall brick window"> | [`wall_brick_window`](models/cyberpunk/wall_brick_window.glb) | 4.00 × 3.00 × 0.62 | 220 | - |
| <img src="previews/wall_brick_balcony.png" width="72" alt="wall brick balcony"> | [`wall_brick_balcony`](models/cyberpunk/wall_brick_balcony.glb) | 4.00 × 3.00 × 1.50 | 544 | - |
| <img src="previews/ground_shop.png" width="72" alt="ground shop"> | [`ground_shop`](models/cyberpunk/ground_shop.glb) | 4.00 × 4.00 × 0.75 | 670 | - |
| <img src="previews/ground_shutter.png" width="72" alt="ground shutter"> | [`ground_shutter`](models/cyberpunk/ground_shutter.glb) | 4.00 × 4.00 × 0.75 | 420 | - |
| <img src="previews/neon_cat.png" width="72" alt="neon cat"> | [`neon_cat`](models/cyberpunk/neon_cat.glb) | 3.75 × 3.75 × 0.50 | 852 | - |
| <img src="previews/blade_ramen.png" width="72" alt="blade ramen"> | [`blade_ramen`](models/cyberpunk/blade_ramen.glb) | 2.50 × 8.12 × 0.62 | 1,164 | - |
| <img src="previews/vending_zipzap.png" width="72" alt="vending zipzap"> | [`vending_zipzap`](models/cyberpunk/vending_zipzap.glb) | 1.12 × 2.00 × 0.94 | 432 | - |
| <img src="previews/street_lamp.png" width="72" alt="street lamp"> | [`street_lamp`](models/cyberpunk/street_lamp.glb) | 0.50 × 5.62 × 3.25 | 128 | - |
| <img src="previews/lantern_post.png" width="72" alt="lantern post"> | [`lantern_post`](models/cyberpunk/lantern_post.glb) | 2.75 × 3.62 × 0.88 | 236 | - |
| <img src="previews/crate_stack.png" width="72" alt="crate stack"> | [`crate_stack`](models/cyberpunk/crate_stack.glb) | 1.94 × 1.75 × 1.12 | 268 | - |
| <img src="previews/barrel_toxic.png" width="72" alt="barrel toxic"> | [`barrel_toxic`](models/cyberpunk/barrel_toxic.glb) | 0.94 × 1.19 × 1.00 | 896 | - |
| <img src="previews/car_taxi.png" width="72" alt="car taxi"> | [`car_taxi`](models/cyberpunk/car_taxi.glb) | 2.12 × 1.94 × 4.31 | 842 | - |
| <img src="previews/hoverbike.png" width="72" alt="hoverbike"> | [`hoverbike`](models/cyberpunk/hoverbike.glb) | 1.25 × 1.25 × 3.31 | 538 | - |
| <img src="previews/drone_camera.png" width="72" alt="drone camera"> | [`drone_camera`](models/cyberpunk/drone_camera.glb) | 2.00 × 1.06 × 1.38 | 790 | Fly |
| <img src="previews/bld_noodle_stall.png" width="72" alt="bld noodle stall"> | [`bld_noodle_stall`](models/cyberpunk/bld_noodle_stall.glb) | 4.00 × 6.25 × 3.12 | 1,602 | - |
| <img src="previews/hero_runner.png" width="72" alt="hero runner"> | [`hero_runner`](models/cyberpunk/hero_runner.glb) | 0.88 × 1.94 × 0.94 | 822 | Idle, Walk, Run, Aim, Shoot, RunShoot, Hit, Death, Dash, Cheer |
| <img src="previews/civ_punk.png" width="72" alt="civ punk"> | [`civ_punk`](models/cyberpunk/civ_punk.glb) | 1.00 × 2.31 × 0.81 | 832 | Idle, Walk, Run, Talk, Cheer |
| <img src="previews/jackal_slasher.png" width="72" alt="jackal slasher"> | [`jackal_slasher`](models/cyberpunk/jackal_slasher.glb) | 0.88 × 2.38 × 1.06 | 804 | Idle, Walk, Run, Attack, Hit, Death |

### Space and sci-fi (21 models, voxel)
Example scene: [`examples/space.json`](examples/space.json). The full pack is the [Voxel Space Armada](https://pocket-heart.itch.io/voxel-space-armada): 371 models.

| | Model | Size (m) | Triangles | Animations |
|---|---|---|---|---|
| <img src="previews/base_airlock.png" width="72" alt="base airlock"> | [`base_airlock`](models/space/base_airlock.glb) | 4.00 × 4.00 × 4.25 | 428 | Open |
| <img src="previews/base_dome.png" width="72" alt="base dome"> | [`base_dome`](models/space/base_dome.glb) | 12.00 × 7.75 × 12.00 | 7,504 | - |
| <img src="previews/base_landing_pad.png" width="72" alt="base landing pad"> | [`base_landing_pad`](models/space/base_landing_pad.glb) | 20.00 × 2.75 × 20.00 | 2,310 | - |
| <img src="previews/base_turret_gun.png" width="72" alt="base turret gun"> | [`base_turret_gun`](models/space/base_turret_gun.glb) | 4.25 × 4.50 × 8.25 | 914 | Aim |
| <img src="previews/base_light.png" width="72" alt="base light"> | [`base_light`](models/space/base_light.glb) | 2.50 × 5.75 × 1.50 | 100 | - |
| <img src="previews/cargo_crate.png" width="72" alt="cargo crate"> | [`cargo_crate`](models/space/cargo_crate.glb) | 2.00 × 2.00 × 2.50 | 134 | - |
| <img src="previews/ally_interceptor.png" width="72" alt="ally interceptor"> | [`ally_interceptor`](models/space/ally_interceptor.glb) | 9.75 × 3.50 × 10.25 | 1,516 | - |
| <img src="previews/desert_tile_a.png" width="72" alt="desert tile a"> | [`desert_tile_a`](models/space/desert_tile_a.glb) | 8.00 × 1.25 × 8.00 | 910 | - |
| <img src="previews/desert_tile_b.png" width="72" alt="desert tile b"> | [`desert_tile_b`](models/space/desert_tile_b.glb) | 8.00 × 2.00 × 8.00 | 1,444 | - |
| <img src="previews/desert_crater.png" width="72" alt="desert crater"> | [`desert_crater`](models/space/desert_crater.glb) | 8.00 × 2.50 × 8.00 | 2,562 | - |
| <img src="previews/desert_rock_medium.png" width="72" alt="desert rock medium"> | [`desert_rock_medium`](models/space/desert_rock_medium.glb) | 5.50 × 2.00 × 3.75 | 986 | - |
| <img src="previews/desert_mesa.png" width="72" alt="desert mesa"> | [`desert_mesa`](models/space/desert_mesa.glb) | 19.50 × 13.00 × 15.00 | 12,936 | - |
| <img src="previews/crystal_blue_large.png" width="72" alt="crystal blue large"> | [`crystal_blue_large`](models/space/crystal_blue_large.glb) | 6.75 × 7.50 × 6.75 | 3,146 | - |
| <img src="previews/cactus_tall.png" width="72" alt="cactus tall"> | [`cactus_tall`](models/space/cactus_tall.glb) | 4.00 × 5.50 × 1.50 | 442 | - |
| <img src="previews/rover_explorer.png" width="72" alt="rover explorer"> | [`rover_explorer`](models/space/rover_explorer.glb) | 4.50 × 5.25 × 7.50 | 3,584 | Drive |
| <img src="previews/hover_bike.png" width="72" alt="hover bike"> | [`hover_bike`](models/space/hover_bike.glb) | 1.00 × 1.94 × 3.56 | 2,712 | - |
| <img src="previews/marine.png" width="72" alt="marine"> | [`marine`](models/space/marine.glb) | 1.00 × 2.31 × 0.81 | 554 | Idle, Walk, Run, Shoot, Work, Wave, Sit, Fall |
| <img src="previews/astronaut.png" width="72" alt="astronaut"> | [`astronaut`](models/space/astronaut.glb) | 1.00 × 1.88 × 1.06 | 542 | Idle, Walk, Run, Shoot, Work, Wave, Sit, Fall |
| <img src="previews/repair_bot.png" width="72" alt="repair bot"> | [`repair_bot`](models/space/repair_bot.glb) | 1.19 × 1.69 × 1.06 | 1,138 | Idle, Walk, Work |
| <img src="previews/creature_hopper.png" width="72" alt="creature hopper"> | [`creature_hopper`](models/space/creature_hopper.glb) | 1.56 × 2.06 × 1.38 | 2,552 | Idle, Walk, Attack, Death |
| <img src="previews/mech_scout.png" width="72" alt="mech scout"> | [`mech_scout`](models/space/mech_scout.glb) | 3.25 × 7.50 × 4.12 | 2,504 | Idle, Walk, Fire, Destroyed |

### Factory and automation (20 models, low-poly storybook)
Example scene: [`examples/factory.json`](examples/factory.json). The full pack is the [Cogberry: Cozy Factory Automation Kit](https://pocket-heart.itch.io/cogberry): 490 models.

| | Model | Size (m) | Triangles | Animations |
|---|---|---|---|---|
| <img src="previews/belt_brass_straight.png" width="72" alt="belt brass straight"> | [`belt_brass_straight`](models/factory/belt_brass_straight.glb) | 1.00 × 0.59 × 0.94 | 848 | Work |
| <img src="previews/belt_brass_curve_left.png" width="72" alt="belt brass curve left"> | [`belt_brass_curve_left`](models/factory/belt_brass_curve_left.glb) | 0.96 × 0.59 × 0.97 | 1,962 | Work |
| <img src="previews/belt_brass_curve_right.png" width="72" alt="belt brass curve right"> | [`belt_brass_curve_right`](models/factory/belt_brass_curve_right.glb) | 0.96 × 0.59 × 0.97 | 1,962 | Work |
| <img src="previews/wall_brick.png" width="72" alt="wall brick"> | [`wall_brick`](models/factory/wall_brick.glb) | 2.00 × 3.00 × 0.29 | 576 | - |
| <img src="previews/wall_brick_window.png" width="72" alt="wall brick window"> | [`wall_brick_window`](models/factory/wall_brick_window.glb) | 2.00 × 3.00 × 0.40 | 1,272 | - |
| <img src="previews/wall_brick_corner.png" width="72" alt="wall brick corner"> | [`wall_brick_corner`](models/factory/wall_brick_corner.glb) | 0.40 × 3.00 × 0.40 | 228 | - |
| <img src="previews/floor_checker.png" width="72" alt="floor checker"> | [`floor_checker`](models/factory/floor_checker.glb) | 2.00 × 0.25 × 2.00 | 12 | - |
| <img src="previews/sign_berry.png" width="72" alt="sign berry"> | [`sign_berry`](models/factory/sign_berry.glb) | 0.12 × 0.82 × 0.88 | 1,102 | Swing |
| <img src="previews/clock_wall.png" width="72" alt="clock wall"> | [`clock_wall`](models/factory/clock_wall.glb) | 0.76 × 0.76 × 0.11 | 798 | Work |
| <img src="previews/tree_round.png" width="72" alt="tree round"> | [`tree_round`](models/factory/tree_round.glb) | 2.07 × 3.10 × 1.82 | 632 | - |
| <img src="previews/plant_pot.png" width="72" alt="plant pot"> | [`plant_pot`](models/factory/plant_pot.glb) | 0.77 × 1.22 × 0.74 | 978 | - |
| <img src="previews/jam_berry.png" width="72" alt="jam berry"> | [`jam_berry`](models/factory/jam_berry.glb) | 0.31 × 0.30 × 0.31 | 1,450 | - |
| <img src="previews/berries_strawberry.png" width="72" alt="berries strawberry"> | [`berries_strawberry`](models/factory/berries_strawberry.glb) | 0.44 × 0.39 × 0.39 | 1,720 | - |
| <img src="previews/crate_jam.png" width="72" alt="crate jam"> | [`crate_jam`](models/factory/crate_jam.glb) | 0.38 × 0.22 × 0.32 | 1,660 | - |
| <img src="previews/jam_cooker.png" width="72" alt="jam cooker"> | [`jam_cooker`](models/factory/jam_cooker.glb) | 2.00 × 1.79 × 1.02 | 8,996 | Work, Idle, Jam |
| <img src="previews/supply_box.png" width="72" alt="supply box"> | [`supply_box`](models/factory/supply_box.glb) | 1.00 × 1.43 × 1.00 | 4,048 | Work, Idle, Jam |
| <img src="previews/delivery_hatch.png" width="72" alt="delivery hatch"> | [`delivery_hatch`](models/factory/delivery_hatch.glb) | 1.00 × 1.62 × 1.16 | 3,440 | Work, Idle, Jam |
| <img src="previews/gear_large.png" width="72" alt="gear large"> | [`gear_large`](models/factory/gear_large.glb) | 1.58 × 0.46 × 1.58 | 1,710 | Work, Back |
| <img src="previews/engineer.png" width="72" alt="engineer"> | [`engineer`](models/factory/engineer.glb) | 1.26 × 1.68 × 0.44 | 5,438 | Idle, Walk, Run, Carry, CarryIdle, PushButton, Wrench, Hammer, Inspect, Cheer, Tired, Sit, Wave |
| <img src="previews/robot_picker.png" width="72" alt="robot picker"> | [`robot_picker`](models/factory/robot_picker.glb) | 0.67 × 0.93 × 0.51 | 8,334 | Idle, Move, Carry, PickUp, PutDown, Broken, Happy, Charge |

### Hexagon kingdom (20 models, low-poly storybook)
Example scene: [`examples/kingdom.json`](examples/kingdom.json). The full pack is the [Crownacre: Kingdom Builder Kit](https://pocket-heart.itch.io/crownacre): 460 models.

| | Model | Size (m) | Triangles | Animations |
|---|---|---|---|---|
| <img src="previews/house_1.png" width="72" alt="house 1"> | [`house_1`](models/kingdom/house_1.glb) | 1.62 × 0.77 × 1.60 | 3,222 | Open |
| <img src="previews/house_2.png" width="72" alt="house 2"> | [`house_2`](models/kingdom/house_2.glb) | 1.62 × 1.19 × 1.64 | 4,068 | Open |
| <img src="previews/windmill_2.png" width="72" alt="windmill 2"> | [`windmill_2`](models/kingdom/windmill_2.glb) | 1.57 × 1.31 × 1.52 | 2,090 | Ambient |
| <img src="previews/watchtower_1.png" width="72" alt="watchtower 1"> | [`watchtower_1`](models/kingdom/watchtower_1.glb) | 1.12 × 1.59 × 1.22 | 1,280 | Ambient |
| <img src="previews/td_archer_1.png" width="72" alt="td archer 1"> | [`td_archer_1`](models/kingdom/td_archer_1.glb) | 1.05 × 0.61 × 1.10 | 874 | Shoot |
| <img src="previews/tree_round.png" width="72" alt="tree round"> | [`tree_round`](models/kingdom/tree_round.glb) | 0.45 × 0.63 × 0.39 | 364 | - |
| <img src="previews/tree_pine.png" width="72" alt="tree pine"> | [`tree_pine`](models/kingdom/tree_pine.glb) | 0.37 × 0.60 × 0.37 | 372 | - |
| <img src="previews/wood_big.png" width="72" alt="wood big"> | [`wood_big`](models/kingdom/wood_big.glb) | 0.35 × 0.30 × 0.34 | 952 | - |
| <img src="previews/hex_grass.png" width="72" alt="hex grass"> | [`hex_grass`](models/kingdom/hex_grass.glb) | 2.31 × 0.57 × 2.00 | 444 | - |
| <img src="previews/hex_meadow.png" width="72" alt="hex meadow"> | [`hex_meadow`](models/kingdom/hex_meadow.glb) | 2.31 × 0.59 × 2.00 | 1,764 | - |
| <img src="previews/hex_coast_side.png" width="72" alt="hex coast side"> | [`hex_coast_side`](models/kingdom/hex_coast_side.glb) | 2.31 × 0.57 × 2.00 | 778 | - |
| <img src="previews/hex_road_end.png" width="72" alt="hex road end"> | [`hex_road_end`](models/kingdom/hex_road_end.glb) | 2.31 × 0.57 × 2.00 | 738 | - |
| <img src="previews/hex_road_straight.png" width="72" alt="hex road straight"> | [`hex_road_straight`](models/kingdom/hex_road_straight.glb) | 2.31 × 0.57 × 2.00 | 904 | - |
| <img src="previews/hex_road_curve.png" width="72" alt="hex road curve"> | [`hex_road_curve`](models/kingdom/hex_road_curve.glb) | 2.31 × 0.57 × 2.00 | 838 | - |
| <img src="previews/hex_mountain.png" width="72" alt="hex mountain"> | [`hex_mountain`](models/kingdom/hex_mountain.glb) | 2.31 × 1.60 × 2.00 | 1,392 | - |
| <img src="previews/hex_forest.png" width="72" alt="hex forest"> | [`hex_forest`](models/kingdom/hex_forest.glb) | 2.46 × 1.34 × 2.00 | 5,694 | - |
| <img src="previews/hex_field_ripe.png" width="72" alt="hex field ripe"> | [`hex_field_ripe`](models/kingdom/hex_field_ripe.glb) | 2.31 × 0.94 × 2.00 | 4,888 | - |
| <img src="previews/worker.png" width="72" alt="worker"> | [`worker`](models/kingdom/worker.glb) | 0.30 × 0.46 × 0.19 | 2,578 | Idle, Walk, Run, Work, Mine, Build, Farm, Carry, Attack, Hit, Death, Cheer |
| <img src="previews/swordsman.png" width="72" alt="swordsman"> | [`swordsman`](models/kingdom/swordsman.glb) | 0.34 × 0.49 × 0.23 | 3,692 | Idle, Walk, Run, Attack, Hit, Death, Cheer |
| <img src="previews/sheep.png" width="72" alt="sheep"> | [`sheep`](models/kingdom/sheep.glb) | 0.14 × 0.19 × 0.25 | 3,304 | Idle, Walk, Run, Eat, Hit, Death |

## Need more of the same style?
These models are a selection from five complete packs by Pocket Hearth. One price per pack, no tiers: all models as GLB, glTF, FBX and OBJ, the same models as 2D isometric
sprites, a Blender asset library, icons, sounds and a playable Godot 4 game with its source.

| World | Free here | Full pack | Models | What it is |
|---|---|---|---|---|
| Cozy farm | 20 | [Cozy Farm Kit](https://pocket-heart.itch.io/cozy-farm-kit) | 471 | a storybook farm and village with villagers, animals, fishing, festivals and a playable farming game |
| Café and bakery | 17 | [Maple & Mocha: Cozy Café Kit](https://pocket-heart.itch.io/maple-mocha-cafe-kit) | 473 | a cozy café and bakery with food, equipment, staff, guests and a playable café game |
| Fantasy dungeon | 20 | [Gloomhollow: Storybook Dungeon Kit](https://pocket-heart.itch.io/gloomhollow) | 309 | a modular storybook dungeon with heroes, monsters, traps, loot and a playable dungeon crawler |
| Cyberpunk city | 20 | [Nightwire: Voxel Cyberpunk City](https://pocket-heart.itch.io/nightwire) | 377 | a neon voxel city with buildings, vehicles, characters and a playable arcade game |
| Space and sci-fi | 21 | [Voxel Space Armada](https://pocket-heart.itch.io/voxel-space-armada) | 371 | voxel spaceships, aliens, stations, planets and mechs, with a playable arcade shooter |
| Factory and automation | 20 | [Cogberry: Cozy Factory Automation Kit](https://pocket-heart.itch.io/cogberry) | 490 | a cozy factory with belts, pipes, machines, trains, workers and a playable automation game |
| Hexagon kingdom | 20 | [Crownacre: Kingdom Builder Kit](https://pocket-heart.itch.io/crownacre) | 460 | a tiny hexagon kingdom with buildings that grow, armies, towers, dragons and a playable strategy game |

## How they were made
These models were created procedurally in Blender by Python scripts written with the help of an AI assistant (Claude). No AI image or 3D-model generators were used, and no
third-party artwork was used as input.

## License
[CC0 1.0](LICENSE): public domain. The full packs have their own license.
