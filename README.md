# Floralia — A Year in Bloom

A single-file, real-time 3D flower garden built with Three.js: four blended seasons, a full day/night cycle, HDR-style post-processing, an instanced procedural forest, photographic clouds, a walkable valley and two little gardeners exploring the blooms — together, as a tiny 2-player game.

## Live demo

**https://prashantzzz.github.io/floralia/**

## 2-player mode

Open the link and you are dropped straight into the garden:

- **1st visitor** becomes the **Boy**, **2nd visitor** becomes the **Girl**. Both control their own character live — `W A S D` walk, mouse to look, `Shift` to sprint — and see each other move in real time.
- **Everyone else** joins as a **spectator**: they get a free orbit view of the pair and cannot move either character.
- If a player leaves, their seat frees up after a few seconds and the earliest spectator (or next visitor) takes it.
- The big Sea Story screen is shared between the two players: when either opens or closes it, it opens or closes for both.
- No server or account is needed (poses are relayed through a public MQTT-over-WebSocket broker).
- Optional URL parameters: `?room=yourcode` for a private room with your partner (letters, digits, `-`, `_`), `?mp=0` for the classic solo garden with the auto-strolling couple.

## Controls

- **Speed / Season / Time** sliders in the top-left panel
- **Roam** (`R`) — in solo mode, walk as the couple; in 2-player mode you stay in your own third-person view (click the garden to capture the mouse and look around). `R` / `Esc` leaves roam (in 2-player mode your character stays where it is; press `R` to take control again).
- **Click** the blooms to ruffle them (in Roam, click with the reticle)
- **Sea Story screen** — walk down to the beach and tap the glowing rune stone (on the right side of the shore) to unfold a huge screen above the sea. Hover and scroll (or drag) the article on the left to read; click the left/right arrows (or drag the picture) to flip through the postcards. Tap the rune stone again to close the screen. In Roam, aim with the reticle at the centre of the view.
- **Beach loungers** — tap either of the two premium loungers to lay back on the cushions, facing the sea. The camera glides to a straight-on, zoomed-out beach view where the giant Sea Story screen and the two loungers fill the frame. **Drag** to look around, **double-click** to re-center the view, and press `R` (or click a lounger) to get up. In 2-player mode each player lies on their own lounger while the other keeps playing.
- **Buttons** — every button (HUD, in-map arrows, rune stone, loungers) plays a soft synthesized tap sound.
- **Fullscreen** — button or `F`

## Credits

- Flowers, trees & shrubs: [mint.gg](https://mint.gg) (CC0)
- Meadow grass: [tevy.dev](https://tevy.dev) (CC0)
- Walkers (FlowerSeller & FarmHand): [Gobkit](https://gobkit.com) (CC0)
- Ground textures, sky panorama: [Poly Haven](https://polyhaven.com) (CC0)
- 3D engine: [three.js](https://threejs.org)
- 2-player relay: [MQTT.js](https://github.com/mqttjs/MQTT.js) over the public EMQX broker (`broker.emqx.io`)
