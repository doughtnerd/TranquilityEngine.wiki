# Interface: ProjectSettings

Defined in: [src/engine/core/settings.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L18)

Project settings, normally loaded from the game's `project.json`: the core's sections (`CoreProjectSettings`) and
those other domains declare (ADR 0509). A domain adds its section by merging its key into this interface and
registering its parse with `registerSettingsSection` (2D lighting, navigation, audio, languages, subtitles).

## Extends

- `CoreProjectSettings`

## Properties

### audio

```ts
audio: AudioSettings;
```

Defined in: [src/engine/audio/settings.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/settings.ts#L50)

Audio mixer buses, snapshots, ducking and the backend (ADR 0097, 0098): `audio.json`'s runtime view (ADR 0344), never a `project.json` section. Omitted: Master with Music, SFX, UI and Voice.

***

### autoload

```ts
autoload: string[];
```

Defined in: [src/engine/core/settings.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L99)

Scene/prefab files instanced under the World root at startup; they persist across scene loads (ADR 0016).

#### Inherited from

`CoreProjectSettings.autoload`

***

### bootstrap?

```ts
bootstrap?: BootstrapSetting;
```

Defined in: [src/engine/core/settings.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L101)

Which Worlds the Engine creates at start (ADR 0032). Omitted: the default bootstrap, one World.

#### Inherited from

`CoreProjectSettings.bootstrap`

***

### display

```ts
display: object;
```

Defined in: [src/engine/core/settings.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L23)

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

#### Inherited from

`CoreProjectSettings.display`

***

### graphics

```ts
graphics: GraphicsSettings;
```

Defined in: [src/engine/core/settings.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L86)

Graphics quality tiers (ADR 0050). Omitted: Low, Medium, High and Ultra, defaulting to High.

#### Inherited from

`CoreProjectSettings.graphics`

***

### input

```ts
input: object;
```

Defined in: [src/engine/core/settings.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L92)

Input players (ADR 0337): how players join, and how many local players there can be. `single` (default):
player 0 owns every device; `onePerDevice`: the keyboard and pointer are one player, each gamepad another;
`pressToJoin`: a device's first press makes it a new player; `manual`: the game joins players (`InputPlayers`).

#### actionSets

```ts
actionSets: string[];
```

Action set assets (`*.actions.json`, ADR 0433) defined at boot, in this order.

#### join

```ts
join: InputJoinPolicy;
```

#### maxPlayers

```ts
maxPlayers: number;
```

#### Inherited from

`CoreProjectSettings.input`

***

### languages

```ts
languages: LanguageSettings;
```

Defined in: [src/engine/localisation/languages.ts:351](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/languages.ts#L351)

The game's languages for text and audio (ADR 0354 §1, 0356 §3, 0357 §2): codes, reference, default, fallbacks,
shipping, fonts, direction, voice. Omitted: English only (`localisation/languages.ts`).

***

### lateSection?

```ts
lateSection?: object;
```

Defined in: [src/engine/tests/runtimeSettings.test.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/tests/runtimeSettings.test.ts#L101)

A section this test registers late, as a domain loaded after the settings were resolved would.

#### level

```ts
level: number;
```

***

### lighting2D

```ts
lighting2D: Lighting2DSettings;
```

Defined in: [src/engine/render/lights2D/settings.ts:122](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/lights2D/settings.ts#L122)

2D lighting (ADR 0399): the light blend styles. Omitted: one, Multiply.

***

### name

```ts
name: string;
```

Defined in: [src/engine/core/settings.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L22)

#### Inherited from

`CoreProjectSettings.name`

***

### navigation

```ts
navigation: NavigationSettings;
```

Defined in: [src/engine/settingsSections.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/settingsSections.ts#L17)

Built-in navigation (ADR 0065): agent types, areas, voxel sizes, runtime budgets. Omitted: one person-sized walker.

***

### physics

```ts
physics: object;
```

Defined in: [src/engine/core/settings.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L41)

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
gravity: [number, number] | [number, number, number];
```

Gravity in m/s²: `[x, y]`, or `[x, y, z]` for 3D physics (z is 0 when left out, ADR 0045).

#### layers

```ts
layers: string[];
```

Named collision layers (max 16). Index 0 is the default layer.

#### Inherited from

`CoreProjectSettings.physics`

***

### plugins?

```ts
plugins?: PluginSettings;
```

Defined in: [src/engine/core/settings.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L106)

Per-project plugin enabling (ADR 0133): only what's off is stored, so new first-party plugins default on.
A plugin is also off when one it depends on is. Names are read by the hosts (`resolveEnabledPlugins`).

#### Inherited from

`CoreProjectSettings.plugins`

***

### render

```ts
render: object;
```

Defined in: [src/engine/core/settings.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L58)

#### layers

```ts
layers: string[];
```

The project's layers (ADR 0696, Unity's Tags and Layers): index = layer number (0–30), entry 0 always "Default",
"" an unnamed slot. Nodes have one (`GameObject.layer`); cameras and lights cull by a mask of them. Optional in
`project.json`: `["Default"]`.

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

#### recordWarmUp

```ts
recordWarmUp: boolean;
```

Whether editor play mode records the content whose shaders the warm-up missed into the scene's warm file
(`<scene>.warm.json`, ADR 0616 §3), which later loads warm. Optional in `project.json`: true.

#### sortingLayers

```ts
sortingLayers: string[];
```

Sorting layers from back to front (ADR 0014).

#### ySortedLayers

```ts
ySortedLayers: string[];
```

The sorting layers that are y-sorted (ADR 0440): draws with the same order in layer sort by their sort point's world
height, higher first. Names from `sortingLayers`. Optional in `project.json`: none.

#### Inherited from

`CoreProjectSettings.render`

***

### subtitles

```ts
subtitles: SubtitleProjectSettings;
```

Defined in: [src/engine/localisation/subtitleSettings.ts:125](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/subtitleSettings.ts#L125)

Subtitles (ADR 0357 §5): player defaults, reading speed, speakers. Omitted: the defaults (`localisation/subtitleSettings.ts`).

***

### time

```ts
time: object;
```

Defined in: [src/engine/core/settings.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L36)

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

#### Inherited from

`CoreProjectSettings.time`
