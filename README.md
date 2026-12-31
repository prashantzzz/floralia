# Floralia — A Year in Bloom

A single-file, real-time 3D flower garden built with Three.js: four blended seasons, a full day/night cycle, HDR-style post-processing, an instanced procedural forest, photographic clouds, a walkable valley and two walkers exploring the blooms — together, as a tiny 2-player game.

## Live demo

**https://prashantzzz.github.io/floralia/**

## 2-player mode

Open the link and you are dropped straight into the garden:

- **1st visitor** becomes the **Boy**, **2nd visitor** becomes the **Girl**. Both control their own character live — `W A S D` to walk, hold to sprint, mouse to look, `Shift` to sprint sooner — and see each other move in real time.
- **Everyone else** joins as a **spectator**: they get a free orbit view of the pair and cannot move either character.
- If a player leaves, their seat frees up after a few seconds and the earliest spectator (or next visitor) takes it.
- The big Sea Story screen is shared between the two players: when either opens or closes it, it opens or closes for both.
- **Shared weather** — either player can adjust Speed, Season and Time. Both players and spectators follow the same day, seasonal weather and sky. New arrivals pick up the room’s current settings. Each PC still chooses its own rendering quality.
- No server or account is needed (poses are relayed through a public MQTT-over-WebSocket broker).
- Optional URL parameters: `?room=yourcode` for a separate room with your partner on the public broker (letters, digits, `-`, `_`), `?mp=0` for the classic solo garden with the auto-strolling couple.

## Controls

- **Speed / Season / Time** sliders in the top-left panel
- **Roam** (`R`) — in solo mode, walk as the couple; in 2-player mode you stay in your own third-person view (click the garden to capture the mouse and look around). `R` / `Esc` leaves roam (in 2-player mode your character stays where it is; press `R` to take control again).
- **Click** the blooms to ruffle them (in Roam, click with the reticle)
- **Collision** — while roaming, walk around tree trunks, the rune stone, loungers and the other player. Flowers and grass stay passable. Seasonal trunks disappear from collision as the trees fade away.
- **Hug** (`H`) — when both characters are within 1.7 metres, click **Hug** or press `H`. The camera moves to a side view while they embrace. Either player can press `H` again or move to let go early. The hug ends automatically after five seconds. Spectators can watch, and the same control works in solo mode. When the mouse is captured, use `H`.
- **Sea Story screen** — walk down to the beach and tap the glowing rune stone (on the right side of the shore) to unfold a huge screen above the sea. Hover and scroll (or drag) the article on the left to read; click the left/right arrows (or drag the picture) to flip through the postcards. Tap the rune stone again to close the screen. In Roam, aim with the reticle at the centre of the view.
- **Beach loungers** — tap either of the two premium loungers to lay back on the cushions, facing the sea. The camera glides to a straight-on, zoomed-out beach view where the giant Sea Story screen and the two loungers fill the frame. **Drag** to look around, **double-click** to re-center the view, and press `R` (or click a lounger) to get up. In 2-player mode each player lies on their own lounger while the other keeps playing.
- **Buttons** — every button (HUD, in-map arrows, rune stone, loungers) plays a soft synthesized tap sound.
- **Fullscreen** — button or `F`

## Rendering and movement

The game adjusts resolution automatically and caps pixel count on large displays. Use `?lite=1` to reduce distant vegetation and disable bloom, or `?msaa=0` to turn off multisampling. For repeatable comparisons, `?mp=0&rs=0.7` locks the internal resolution scale and starts solo mode. Combine options with `&`.

The forest is grouped into spatial cells. Large flower and grass batches keep a reusable list of visible transforms. The renderer combines tone mapping and colour grading in one pass. The output shader extension targets Three.js r169, so check it when updating the engine.

Movement checks a 4 m grid of circular footprints only while moving. This adds no rendered geometry or physics dependency. The two walkers share a wider footprint in solo mode. Weather edits travel separately from movement packets. Slider drags are rate-limited, and the existing room heartbeat carries the latest settings and timing corrections. Weather particles use a shared seed and follow each viewer’s camera.

Hold WASD or the arrow keys to walk at 1.8 world units per second, then accelerate automatically to a full sprint at 6.8 after 1.65 seconds. Shift reaches the same sprint in half a second. Changing direction preserves the ramp. Stop moving to reset it.

Both players use the same distance-driven gait and two-segment leg solver. The feet follow the triangles of the ground mesh.

Local controls respond immediately. Moving players send about 30 poses per second, with extra updates for abrupt turns and gait changes. Idle players send four per second. Remote movement follows the sender’s frame timestamps with a 14–85 ms adaptive buffer. If a packet arrives late, the game predicts at most 100 ms of travel, then waits for fresh input. These figures exclude network transit time. Room names, player roles, shared screen controls and MQTT topics remain compatible with the original game. Both players should reload the updated version for the full benefit.

For profiling, inspect `window.__garden.rendererInfo()` after loading. These counts include the whole frame. Compare the same camera, season, clock and quality settings. Use the browser performance profiler for frame times on the target GPU.

## Credits

- Flowers, trees & shrubs: [mint.gg](https://mint.gg) (CC0)
- Meadow grass: [tevy.dev](https://tevy.dev) (CC0)
- Walkers use procedural Three.js meshes with sculpted faces and vertex colours. The characters use no photo textures.
- Ground textures, sky panorama: [Poly Haven](https://polyhaven.com) (CC0)
- 3D engine: [three.js](https://threejs.org)
- 2-player relay: [MQTT.js](https://github.com/mqttjs/MQTT.js) over the public EMQX broker (`broker.emqx.io`)
