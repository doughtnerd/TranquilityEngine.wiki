# Interface: ProjectSettings

Defined in: [src/engine/core/settings.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L17)

Project settings, normally loaded from the game's `project.json`.

## Properties

### audio

```ts
audio: AudioSettings;
```

Defined in: [src/engine/core/settings.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L70)

Audio mixer buses, snapshots, ducking and the backend (ADR 0097, 0098): `audio.json`'s runtime view (ADR 0344), never a `project.json` section. Omitted: Master with Music, SFX, UI and Voice.

***

### autoload

```ts
autoload: string[];
```

Defined in: [src/engine/core/settings.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L78)

Scene/prefab files instanced under the World root at startup; they persist across scene loads (ADR 0016).

***

### bootstrap?

```ts
bootstrap?: BootstrapSetting;
```

Defined in: [src/engine/core/settings.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L80)

Which Worlds the Engine creates at start (ADR 0032). Omitted: the default bootstrap, one World.

***

### display

```ts
display: object;
```

Defined in: [src/engine/core/settings.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L19)

#### backgroundColor

```ts
backgroundColor: string;
```

#### height

```ts
height: number;
```

#### scaleMode

```ts
scaleMode: ScaleMode;
```

How the canvas fits its container (ADR 0116): "fit" keeps the aspect ratio and scales to the
largest size that fits (letterboxed); "stretch" fills the container, ignoring the aspect
ratio; "pixel-perfect" scales by whole numbers only (falling back to "fit" when the
container is smaller than the reference size).

#### width

```ts
width: number;
```

Reference resolution. The canvas keeps this aspect ratio and scales to fit its container.

***

### graphics

```ts
graphics: GraphicsSettings;
```

Defined in: [src/engine/core/settings.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L66)

Graphics quality tiers (ADR 0050). Omitted: Low, Medium, High and Ultra, defaulting to High.

***

### input

```ts
input: object;
```

Defined in: [src/engine/core/settings.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L76)

Input players (ADR 0337): how players join, and how many local players there can be. `single` (default):
player 0 owns every device; `onePerDevice`: the keyboard and pointer are one player, each gamepad another;
`pressToJoin`: a device's first press makes it a new player; `manual`: the game joins players (`InputPlayers`).

#### join

```ts
join: InputJoinPolicy;
```

#### maxPlayers

```ts
maxPlayers: number;
```

***

### languages

```ts
languages: LanguageSettings;
```

Defined in: [src/engine/core/settings.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L90)

The game's languages for text and audio (ADR 0354 §1, 0356 §3, 0357 §2): codes, reference, default, fallbacks,
shipping, fonts, direction, voice. Omitted: English only (`localisation/languages.ts`).

***

### name

```ts
name: string;
```

Defined in: [src/engine/core/settings.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L18)

***

### navigation

```ts
navigation: NavigationSettings;
```

Defined in: [src/engine/core/settings.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L68)

Built-in navigation (ADR 0065): agent types, areas, voxel sizes, runtime budgets. Omitted: one person-sized walker.

***

### physics

```ts
physics: object;
```

Defined in: [src/engine/core/settings.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L37)

#### backend2d?

```ts
backend2d?: string;
```

The physics backend for 2D and for 3D, by id (ADR 0137; Rapier's is `"rapier"`). Omitted: the only
one enabled. Backends come from plugins, so the engine checks only the form (`RUNTIME_SETTINGS.physics`).

#### backend3d?

```ts
backend3d?: string;
```

#### collisionMatrix?

```ts
collisionMatrix?: Record<string, string[]>;
```

Which layers collide, as symmetric pairs: `{ "Player": ["Ground", "Obstacle"] }`.
When omitted, every layer collides with every other layer.

#### gravity

```ts
gravity: [number, number, number] | [number, number];
```

Gravity in m/s²: `[x, y]`, or `[x, y, z]` for 3D physics (z is 0 when left out, ADR 0045).

#### layers

```ts
layers: string[];
```

Named collision layers (max 16). Index 0 is the default layer.

***

### plugins?

```ts
plugins?: PluginSettings;
```

Defined in: [src/engine/core/settings.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L85)

Per-project plugin enabling (ADR 0133): only what's off is stored, so new first-party plugins default on.
A plugin is also off when one it depends on is. Names are read by the hosts (`resolveEnabledPlugins`).

***

### render

```ts
render: object;
```

Defined in: [src/engine/core/settings.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L54)

#### maxDecals

```ts
maxDecals: number;
```

How many decals each World's `Decals` pool holds of each kind, 3D and 2D (ADR 0395); spawning past it fades out
the oldest. Placed decal Components don't count. Optional in `project.json`: 1000.

#### pixelsPerUnit

```ts
pixelsPerUnit: number;
```

Default sprite pixels per world unit (ADR 0014).

#### sortingLayers

```ts
sortingLayers: string[];
```

Sorting layers from back to front (ADR 0014).

***

### subtitles

```ts
subtitles: SubtitleProjectSettings;
```

Defined in: [src/engine/core/settings.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L92)

Subtitles (ADR 0357 §5): player defaults, reading speed, speakers. Omitted: the defaults (`localisation/subtitleSettings.ts`).

***

### time

```ts
time: object;
```

Defined in: [src/engine/core/settings.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L32)

#### fixedDeltaTime

```ts
fixedDeltaTime: number;
```

#### maxFrameTime

```ts
maxFrameTime: number;
```

#### maxSubSteps

```ts
maxSubSteps: number;
```
