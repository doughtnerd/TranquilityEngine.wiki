# Interface: ImportSettings

Defined in: [src/engine/scene/importSettings.ts:146](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L146)

## Properties

### ambisonic

```ts
ambisonic: AmbisonicImport | null;
```

Defined in: [src/engine/scene/importSettings.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L176)

Audio (ADR 0162 §2.4): the clip is ambisonic; null (absent) for an ordinary clip.

***

### animation

```ts
animation: ModelAnimationSettings | null;
```

Defined in: [src/engine/scene/importSettings.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L201)

Models (ADR 0371): skin influences, the bone map and its profile, the retarget source pose and the clips cut from
each take, parsed by `animation/import/clips.ts`; null (absent) when every value is the default.

***

### compression

```ts
compression: TextureCompression;
```

Defined in: [src/engine/scene/importSettings.ts:153](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L153)

***

### encoding

```ts
encoding: SidecarEncoding | null;
```

Defined in: [src/engine/scene/importSettings.ts:184](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L184)

Audio (ADR 0351 §2): the file's encoding overrides and profile; null (absent) when it inherits everything.

***

### facing

```ts
facing: ModelFacing;
```

Defined in: [src/engine/scene/importSettings.ts:192](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L192)

Models (ADR 0164): the file's +Z faces forward (x mirrored) or back (z mirrored).

***

### filter

```ts
filter: TextureFilter;
```

Defined in: [src/engine/scene/importSettings.ts:148](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L148)

***

### flipbooks

```ts
flipbooks: Record<string, SpriteFlipbook>;
```

Defined in: [src/engine/scene/importSettings.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L168)

Images (ADR 0371): flipbooks by name, each a clip `image.png#Flip/<name>` over the named slices.

***

### generated

```ts
generated: GeneratedProvenance | null;
```

Defined in: [src/engine/scene/importSettings.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L186)

Audio (ADR 0360 §6): where a baked sample came from (generator, patch hash, seed, variation); null (absent) otherwise.

***

### loopEnd

```ts
loopEnd: number | null;
```

Defined in: [src/engine/scene/importSettings.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L174)

Audio (ADR 0158 §4): the loop region's end in seconds (exclusive), or null to use the file's own.

***

### loopStart

```ts
loopStart: number | null;
```

Defined in: [src/engine/scene/importSettings.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L172)

Audio (ADR 0158 §4): the loop region's start in seconds, or null to use the file's own. Wins over the file.

***

### materials

```ts
materials: Record<string, string>;
```

Defined in: [src/engine/scene/importSettings.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L196)

Models (ADR 0089): a material asset (`asset:` path) drawn in place of each of the model's own materials, by the material's name.

***

### maxSize

```ts
maxSize: number;
```

Defined in: [src/engine/scene/importSettings.ts:152](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L152)

Largest side in pixels; 0 = no limit (ADR 0115).

***

### mipmaps

```ts
mipmaps: boolean;
```

Defined in: [src/engine/scene/importSettings.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L150)

***

### normalMapGreen

```ts
normalMapGreen: "up" | "down";
```

Defined in: [src/engine/scene/importSettings.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L166)

Images (ADR 0414): the normal map's green channel points up (OpenGL, default) or down (DirectX).

***

### normals

```ts
normals: ModelNormals;
```

Defined in: [src/engine/scene/importSettings.ts:190](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L190)

***

### pivot

```ts
pivot: [number, number];
```

Defined in: [src/engine/scene/importSettings.ts:158](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L158)

***

### pivots

```ts
pivots: ModelPivots;
```

Defined in: [src/engine/scene/importSettings.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L194)

Models (ADR 0118): one mesh referenced on its own (`m.glb#Wheel`) is in its node's space ("node") or the model's ("model").

***

### pixelsPerUnit

```ts
pixelsPerUnit: number;
```

Defined in: [src/engine/scene/importSettings.ts:147](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L147)

***

### platforms

```ts
platforms: Partial<Record<ImportPlatform, PlatformOverrides>>;
```

Defined in: [src/engine/scene/importSettings.ts:157](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L157)

Per-platform overrides of the image settings above; applied by `resolveImportSettings`.

***

### sample

```ts
sample: SampleEdits | null;
```

Defined in: [src/engine/scene/importSettings.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L182)

Audio (ADR 0342): the sample's non-destructive edits (loops, markers, trim, tempo, root, normalisation, baked
effects…), parsed by `audio/sample/format.ts`; null (absent) for a file nobody edited. When present its `loops`
replace `loopStart`/`loopEnd` (`sampleEditsFromSidecar`).

***

### scale

```ts
scale: number;
```

Defined in: [src/engine/scene/importSettings.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L188)

Models (ADR 0044): multiplies the model's size.

***

### secondaryTextures

```ts
secondaryTextures: Record<string, string>;
```

Defined in: [src/engine/scene/importSettings.ts:164](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L164)

Images (ADR 0414): textures laid out like this one, by name (`normalMap`, `maskMap`; others are kept for shader
graph sprite targets), as `asset:` paths. Every slice samples them at its own UV.

***

### sourceSize

```ts
sourceSize: [number, number] | null;
```

Defined in: [src/engine/scene/importSettings.ts:155](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L155)

Images in a game build (ADR 0119): the authored size `[width, height]` of an image the export shrank, so sprites, tiles and slices keep their authored size. Never written by the editor.

***

### sprites

```ts
sprites: SpriteSlice[];
```

Defined in: [src/engine/scene/importSettings.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L159)

***

### stream

```ts
stream: boolean;
```

Defined in: [src/engine/scene/importSettings.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L170)

***

### upAxis

```ts
upAxis: ModelUpAxis;
```

Defined in: [src/engine/scene/importSettings.ts:189](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L189)

***

### volume

```ts
volume: number;
```

Defined in: [src/engine/scene/importSettings.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L169)

***

### wrap

```ts
wrap: TextureWrap;
```

Defined in: [src/engine/scene/importSettings.ts:149](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L149)
