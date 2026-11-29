# Home

Myco Engine is a 2D and 3D game engine for TypeScript. You write Unity-style behaviors on GameObjects arranged in a node graph, the engine renders with Babylon.js, and the editor runs on the desktop (Tauri) or in a browser. Games ship to the web, the desktop and Android.

The engine is in active development. These pages describe what's on `master` today. Anything not described here may be missing or may change.

## Getting started

1. Install Node.js, then clone the repository and run:

   ```shell
   npm install
   npm run dev
   ```

2. Open http://localhost:3000/editor.html. The editor opens on its start screen. Open the **Flappy Bird** sample and press **Play** (space, up arrow or click to flap).
3. In a browser the editor opens samples read-only. For the desktop editor run `npm run tauri:dev`; it needs [Rust](https://rustup.rs/) for [Tauri](https://v2.tauri.app/). There, **Make a Copy…** copies a sample into a folder you can edit and save.
4. Read [The editor](The-editor) for the windows and panels, then [Worlds](Worlds) and [Transforms and rotation](Transforms-and-rotation) for how a game is put together.

To build a game for players, run `npm run build` once, then `npm run export -- <projectDir> --target web` (or `--target desktop`).

## Guides

| Area | Pages |
| --- | --- |
| Basics | [The editor](The-editor) · [Worlds](Worlds) · [Transforms and rotation](Transforms-and-rotation) · [Writing a plugin](Writing-a-plugin) · [The debug link](The-debug-link-connecting-tools-to-a-running-game) |
| Gameplay | [Input](Input-actions-contexts-and-players) · [Physics](Physics) · [Navigation](Navigation) · [Tilemaps](Tilemaps) · [Game UI](Game-UI) · [Animation](Animation) · [Animation performance](Animation-performance) · [Multiplayer](Multiplayer) |
| Rendering | [Materials, shaders and batching](Materials-shaders-and-batching) · [Levels of detail](Levels-of-detail-and-occlusion-culling) · [Skies](Skies) · [Water](Water) · [Decals](Decals) · [Lines and trails](Lines-and-trails) · [2D lighting](2D-lighting) · [Fog, camera rays and spatial audio](Fog-camera-rays-and-spatial-audio) |
| Audio | [Playing sound](Playing-sound) · [Why is there no sound?](Why-is-there-no-sound) · [Playlists](Playlists) · [Interactive music](Interactive-music) · [Sound generators](Sound-generators) · [Spatial audio](Spatial-audio) · [Audio mixer](Audio-mixer) · [Live mixing and ducking](Live-mixing-and-ducking) · [Loudness](Loudness-targets-and-Bus-loudness) · [Audio profiler](Audio-profiler-and-capture-files) · [Audio takes](Audio-takes) · [Audio mix API](Audio-mix-API-reference) · [Minimum versions](Audio-core-minimum-browser-and-webview-versions) |

## Reference

- [API reference](API-Reference): every class, function and type the `myco` module exports, generated from the source.
- [FAQ](FAQ): short answers that point into the guides.
- [News](News): what changed recently, newest first.

## For contributors

Design decisions, plans and architecture notes stay in the repository: start at [docs/README.md](https://github.com/doughtnerd/TranquilityEngine/blob/master/docs/README.md). This wiki is built from [`docs/wiki/`](https://github.com/doughtnerd/TranquilityEngine/tree/master/docs/wiki), so change a page there in a pull request; edits made on the wiki itself are not kept.

---

[Source of this page](https://github.com/doughtnerd/TranquilityEngine/blob/master/docs/wiki/Home.md)
