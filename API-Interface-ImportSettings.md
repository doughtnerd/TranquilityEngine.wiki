# Interface: ImportSettings

Defined in: [src/engine/scene/importSettings.ts:202](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L202)

## Properties

### ambisonic

```ts
ambisonic: AmbisonicImport | null;
```

Defined in: [src/engine/scene/importSettings.ts:232](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L232)

Audio (ADR 0162 §2.4): the clip is ambisonic; null (absent) for an ordinary clip.

***

### animation

```ts
animation: ModelAnimationSettings | null;
```

Defined in: [src/engine/scene/importSettings.ts:257](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L257)

Models (ADR 0371): skin influences, the bone map and its profile, the retarget source pose and the clips cut from
each take, parsed by `animation/import/clips.ts`; null (absent) when every value is the default.

***

### compression

```ts
compression: TextureCompression;
```

Defined in: [src/engine/scene/importSettings.ts:209](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L209)

***

### encoding

```ts
encoding: SidecarEncoding | null;
```

Defined in: [src/engine/scene/importSettings.ts:240](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L240)

Audio (ADR 0351 §2): the file's encoding overrides and profile; null (absent) when it inherits everything.

***

### facing

```ts
facing: ModelFacing;
```

Defined in: [src/engine/scene/importSettings.ts:248](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L248)

Models (ADR 0164): the file's +Z faces forward (x mirrored) or back (z mirrored).

***

### filter

```ts
filter: TextureFilter;
```

Defined in: [src/engine/scene/importSettings.ts:204](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L204)

***

### flipbooks

```ts
flipbooks: ImportSectionValue<"flipbooks">;
```

Defined in: [src/engine/scene/importSettings.ts:224](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L224)

Images (ADR 0371): flipbooks by name, each a clip `image.png#Flip/<name>` over the named slices (`animation/sprites/sidecar.ts`).

***

### generated

```ts
generated: GeneratedProvenance | null;
```

Defined in: [src/engine/scene/importSettings.ts:242](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L242)

Audio (ADR 0360 §6): where a baked sample came from (generator, patch hash, seed, variation); null (absent) otherwise.

***

### loopEnd

```ts
loopEnd: number | null;
```

Defined in: [src/engine/scene/importSettings.ts:230](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L230)

Audio (ADR 0158 §4): the loop region's end in seconds (exclusive), or null to use the file's own.

***

### loopStart

```ts
loopStart: number | null;
```

Defined in: [src/engine/scene/importSettings.ts:228](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L228)

Audio (ADR 0158 §4): the loop region's start in seconds, or null to use the file's own. Wins over the file.

***

### materials

```ts
materials: Record<string, string>;
```

Defined in: [src/engine/scene/importSettings.ts:252](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L252)

Models (ADR 0089): a material asset (`asset:` path) drawn in place of each of the model's own materials, by the material's name.

***

### maxSize

```ts
maxSize: number;
```

Defined in: [src/engine/scene/importSettings.ts:208](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L208)

Largest side in pixels; 0 = no limit (ADR 0115).

***

### mipmaps

```ts
mipmaps: boolean;
```

Defined in: [src/engine/scene/importSettings.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L206)

***

### normalMapGreen

```ts
normalMapGreen: "up" | "down";
```

Defined in: [src/engine/scene/importSettings.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L222)

Images (ADR 0414): the normal map's green channel points up (OpenGL, default) or down (DirectX).

***

### normals

```ts
normals: ModelNormals;
```

Defined in: [src/engine/scene/importSettings.ts:246](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L246)

***

### pivot

```ts
pivot: [number, number];
```

Defined in: [src/engine/scene/importSettings.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L214)

***

### pivots

```ts
pivots: ModelPivots;
```

Defined in: [src/engine/scene/importSettings.ts:250](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L250)

Models (ADR 0118): one mesh referenced on its own (`m.glb#Wheel`) is in its node's space ("node") or the model's ("model").

***

### pixelsPerUnit

```ts
pixelsPerUnit: number;
```

Defined in: [src/engine/scene/importSettings.ts:203](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L203)

***

### platforms

```ts
platforms: Partial<Record<ImportPlatform, PlatformOverrides>>;
```

Defined in: [src/engine/scene/importSettings.ts:213](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L213)

Per-platform overrides of the image settings above; applied by `resolveImportSettings`.

***

### sample

```ts
sample: SampleEdits | null;
```

Defined in: [src/engine/scene/importSettings.ts:238](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L238)

Audio (ADR 0342): the sample's non-destructive edits (loops, markers, trim, tempo, root, normalisation, baked
effects…), parsed by `audio/sample/format.ts`; null (absent) for a file nobody edited. When present its `loops`
replace `loopStart`/`loopEnd` (`sampleEditsFromSidecar`).

***

### scale

```ts
scale: number;
```

Defined in: [src/engine/scene/importSettings.ts:244](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L244)

Models (ADR 0044): multiplies the model's size.

***

### secondaryTextures

```ts
secondaryTextures: Record<string, string>;
```

Defined in: [src/engine/scene/importSettings.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L220)

Images (ADR 0414): textures laid out like this one, by name (`normalMap`, `maskMap`; others are kept for shader
graph sprite targets), as `asset:` paths. Every slice samples them at its own UV.

***

### sourceSize

```ts
sourceSize: [number, number] | null;
```

Defined in: [src/engine/scene/importSettings.ts:211](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L211)

Images in a game build (ADR 0119): the authored size `[width, height]` of an image the export shrank, so sprites, tiles and slices keep their authored size. Never written by the editor.

***

### sprites

```ts
sprites: SpriteSlice[];
```

Defined in: [src/engine/scene/importSettings.ts:215](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L215)

***

### stream

```ts
stream: boolean;
```

Defined in: [src/engine/scene/importSettings.ts:226](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L226)

***

### upAxis

```ts
upAxis: ModelUpAxis;
```

Defined in: [src/engine/scene/importSettings.ts:245](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L245)

***

### volume

```ts
volume: number;
```

Defined in: [src/engine/scene/importSettings.ts:225](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L225)

***

### wrap

```ts
wrap: TextureWrap;
```

Defined in: [src/engine/scene/importSettings.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L205)
