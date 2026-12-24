# LIB_COMFY

Comfy Games: small vector games put together from parts, 35 ready to play, and a button that builds a new one in about a second (0.9, early access).

<!-- PICTURE SLOT: the Comfy Games window with genres, games and stars, one Worm game running -->

**You need:** Windows, an xTalk IDE such as OXT-Beyond, and three neighbours in the same folder: [LIB_DEV](https://github.com/OXTBox/LIB_DEV), [LIB_GAMES](https://github.com/OXTBox/LIB_GAMES) and [raylib-xtalk](https://github.com/OXTBox/raylib-xtalk) (it holds the engine file), saved as `xt3D_Raylib_Livecode_Bridge`. Python 3 for the "Make a new one" button. ComfyUI only if you want to build games as node graphs.

**Start it:**

**Players**
1. Make an empty folder, open a command window in it, and get the four parts (needs [Git](https://git-scm.com)):
   ```
   git clone https://github.com/OXTBox/LIB_COMFY
   git clone https://github.com/OXTBox/LIB_DEV
   git clone https://github.com/OXTBox/LIB_GAMES
   git clone https://github.com/OXTBox/raylib-xtalk xt3D_Raylib_Livecode_Bridge
   ```
2. In the IDE, open `LIB_COMFY/Player/ComfyGames.livecode`.
3. Pick a genre, pick a game, press **PLAY**. **Make a new one** builds another of that genre.

**Developers**
1. Get the four parts as above.
2. Build a game without ComfyUI: in `LIB_COMFY`, `py -3 tools/make_game.py Worm --seed 7`. It prints the new file; `--list` names the genres.
3. For ComfyUI, copy `ComfyUI-Vibecode3D` into its `custom_nodes`, put a file `config.json` in the copy with `{"projects": "C:/you/games"}` (your folder from step 1), restart ComfyUI, and drag in `workflows/brick_variants.json`.

**Ask or report:** [Issues](https://github.com/OXTBox/LIB_COMFY/issues) for bugs, [Discussions](https://github.com/orgs/OXTBox/discussions) for questions.

---

## More about this project

ComfyUI as a Blueprint-style editor for Vibecode3D games. Game parts are **nodes**; you chain
them, set their sliders, press **Queue**, and the **Build Game** node picks up the xTalk script
parts the chain needs and writes a playable `Vibecode3D_Play_<Name>.livecodescript` into
`LIB_COMFY/games`, kept apart from the hand-made games in LIB_GAMES (one ComfyPong demo stays there).

## Layout

| Path | What |
|---|---|
| `ComfyUI-Vibecode3D/` | the node pack (category **Vibecode3D/Vectors**). `assemble.py` builds games and needs no ComfyUI; `preview.py` draws a still frame |
| `parts/cpong/` | the script parts: `core` (always), one `court_*`, one `ball_*`, `control_keys` and/or `control_cpu` |
| `parts/common/vec.part.livecodescript` | shared by every kit but Pong: wire shapes (`Vec.Shape`), floors (`Vec.Decor`), keys, mouse |
| `parts/cbrick` `cwave` `ccoil` `cdodge` `cland` `crock` | the genre kits' game parts (one `core` each) |
| `ComfyUI-Vibecode3D/kits/` | one module a genre kit: what its nodes set, fix-ups, the config handler, header, preview |
| `workflows/<kit>_variants.json` | a starter chain per kit (brick, wave, coil, dodge, lander, rocks), made by `tools/make_kit_workflows.py` from `tools/kit_chains.py` |
| `tests/kit_test.py KIT SEED [dir] [small]` | builds a kit's chain through the node classes (any python3; previews need PIL) |
| `tests/kit_play_test.py` | builds every kit and plays it headless in OXT-Beyond: stand-ins with the autopilot, then the real engine |
| `workflows/vector_pong_variants.json` | drag this into ComfyUI: Game Start, Palette, Court, 4 Paddles, Ball, Match Rules, Build Game, Preview |
| `workflows/vector_pong_variants_api.json` | the same for `tools/queue.sh` |
| `ComfyUI-Vibecode3D/kits/remix.py` | **Remix** (Vibecode3D/Remix, branch `comfy-remix`): variants of the whole hand-made games Squad Buggy and Vector Toss. The originals in LIB_GAMES are only read |
| `workflows/squad_remix.json`, `toss_remix.json` | drag into ComfyUI: Remix Source, the game's nodes, Mutate, Build Game (`_api.json` for `tools/queue.sh 1 5 squad_remix`) |
| `tests/remix_play_test.py [--seeds 1-50] [--real]` | remixes compile and play 600 steps headless |
| `ComfyUI-Vibecode3D/kits/photon.py` | **Photon Ball dangerous mode** (Vibecode3D/Photon Ball, branch `comfy-photon-ball`): seeded walls (ledges, pillars, ramps, kickers, emblems) checked against the fairness rules, and the break rules per match by a danger knob. Remix Source -> Walls -> Break Rules -> Mutate -> Build Game |
| `workflows/photon_dangerous.json` | that chain (genre Photon in the Comfy Games app; `_api.json` for `tools/queue.sh 1 5 photon_dangerous`) |
| `tests/photon_play_test.py [--seeds 1-8] [--real]` | 600 seeds of walls checked, break rules checked, seeds built and played 3000 steps headless; OXT-BEYOND/tests/t65 does the same from xTalk |
| `tools/install.sh` | copies the pack into Comfy Desktop's `custom_nodes` (restart ComfyUI after) |
| `tools/queue.sh [seed] [count]` | queues variants from WSL (ComfyUI on Windows 127.0.0.1:8188, reached through Windows curl) |
| `tools/make_workflow.py` | writes both workflow files |
| `tests/chain_test.py SEED [dir]` | runs a chain without ComfyUI (use Comfy's python.exe: it has PIL) |

## Nodes

- **Game Start**: title, file name, **seed** (set *control after generate* to randomize), master dice.
- **Palette**: five colours from one hue and a scheme; colour fields left at `auto` use them.
- **Pong Court**: size, floor style (classic / grid / rings / bare / random). Sides with a paddle are goal mouths, the rest walls.
- **Paddle**: side, control (arrows / wasd / cpu), team, length, speed, inset (foosball rows), skill, colour, **appear** (chance it is in the game for a seed).
- **Ball**: size, speed, speed-up per hit, top speed, count 1-3, shape.
- **Match Rules**: points to win, levels, speed-up per level.
- **Build Game**: writes the game; outputs the script path, a preview image and the script text.

Every node has **dice** (0 = exactly as set, 1 = up to 60% either way). Same seed, same game.
Build Game also makes the game playable whatever the chain says (adds a home paddle or an
away goal if missing) and prints what it changed on the preview.

## The genre kits (Vibecode3D/... categories)

Start every chain with **Game Start** (and **Palette** if you like); the first node of a kit decides
what Build Game makes. **Arena** (Vibecode3D/Shared) sizes the play area and its floor for every
kit but Pong and the worm. Nodes marked *chain several* add one more each time.

| Kit | Nodes | The game |
|---|---|---|
| Brick Breaker (`cbrick`) | Brick Wall, Bat, Power-Up *(chain several)*, Breaker Rules; Ball from Pong | break every brick; patterns change level by level; tough bricks; wide bat, more balls, slow ball, extra life |
| Wave Shooter (`cwave`) | Shooter Ship, Enemy Wave *(chain several: one a level)*, Shields, Wave Rules | a formation marches and steps down; bombs, divers; shields wear away; waves come round faster |
| Grid Worm (`ccoil`) | Worm Board, Worm, Food *(chain several kinds)*, Worm Rules | grow by eating; walls or wrapping edges; blocks grow each level; gold, shrink and slow food |
| Lane Dodger (`cdodge`) | Runner, Hazard *(chain several)*, Pickup *(chain several)*, Dodge Rules | last the distance; lanes or free running; coins, shields, slow time, extra lives; the floor scrolls |
| Lander (`cland`) | Lander Craft, Ground, Lander Rules | gravity and fuel; turn-and-burn or slide; set down slowly and upright on a pad (narrow pads score more); new ground and a stronger pull each level, wind if you like |
| Rock Blaster (`crock`) | Blaster Ship, Rock Field, Saucer, Rock Rules | turn, thrust and drift through wrapping space; big rocks split in two, then two again; a saucer now and then; one more rock each level |

Each game has an autopilot for tests and demos (`Brick.TestAuto true` ...) and a `State()` line.

## Remix (Squad Buggy, Vector Toss)

**Remix Source** (which game, seed, master dice) starts the chain; **Build Game** ends it. Between them,
any of the game's nodes: **Buggy**, **Terrain**, **Enemies**, **Palette** for Squad Buggy; **Arena**, **Ball**,
**Heroes**, **Rules**, **Palette** for Vector Toss. Their sliders start at the original's numbers and
can't leave a safe range; dice lets the seed move them. A number no node sets is rolled around the
original. **Mutate** pushes up to three numbers to the edge and names them in the title
("SQUAD BUGGY: AIR RAID, TOWER CITY"). **When** nodes add rules, several in a chain: an event (bomber
down, sniper down, flag held, jump...; catch, drop, floor broke, hero falls...) sets off an action
(sparks, score, say, a bomber comes, crater ahead, bounce...; extra hang, mend the floor, crack a
tile). `random` lets the seed pick. Dice 0, no Mutate, no When = the original game.

Squad Buggy's **Terrain** node has a **wreck** knob (23 Nov 2026): how much a bomb wrecks the land, 0 = no
craters, 1 = as made, 2 = craters twice as big (never deeper than 70, and cut so a jump still crosses one).
It sets the game's `kWreck`; Mutate words SOLID GROUND / WRECKED LAND. Needs LIB_GAMES branch `squadbuggy-view`
(the game's `constant kWreck`): merge that first, or every Squad Buggy remix build stops.

## Adding a kind of part

1. Write `parts/<kit>/<part>.part.livecodescript` (handlers use the kit's prefix).
2. Add a node class in `ComfyUI-Vibecode3D/__init__.py` that writes its settings into the game dict
   (for the genre kits: one `_node(...)` line set, calling a function in `kits/<kit>.py`).
3. Teach the kit's `parts_needed` / `config` about it (Pong: `assemble.parts_needed` / `config_handler`).
   Add it to the kit's chain in `tools/kit_chains.py`, run `tools/make_kit_workflows.py` and
   `tests/kit_play_test.py`. Run `tools/install.sh`, restart ComfyUI.

## Adding a genre kit

`kits/__init__.py` says what a kit module holds (KIT, PREFIX, TITLE, fixups, parts_needed, config,
rules_lines, preview). Copy the smallest one (`dodge.py`), write `parts/<kit>/core.part.livecodescript`
on `parts/common/vec` with `Game.OnStart`, `Game.OnUpdate`, `PREFIX.State()` and `PREFIX.TestAuto`,
add the kit to `KITS` in `kits/__init__.py` and `tools/kit_chains.py`.

## Licence

GPL-3.0 (see `LICENSE`), because the xTalk work here is built on the GPL-licensed LiveCode Community 9 engine. Copyright (c) 2026 xAction.

The Python files (`.py`) and other material that is not xTalk are also offered under the MIT licence, Copyright (c) 2026 xAction: you may use them under either licence.
