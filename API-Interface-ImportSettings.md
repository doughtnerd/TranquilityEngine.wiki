# Interface: ImportSettings

Defined in: [src/engine/scene/importSettings.ts:219](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L219)

## Properties

### ambisonic

```ts
ambisonic: AmbisonicImport | null;
```

Defined in: [src/engine/scene/importSettings.ts:249](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L249)

Audio (ADR 0162 §2.4): the clip is ambisonic; null (absent) for an ordinary clip.

***

### animation

```ts
animation: ModelAnimationSettings | null;
```

Defined in: [src/engine/scene/importSettings.ts:274](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L274)

Models (ADR 0371): skin influences, the bone map and its profile, the retarget source pose and the clips cut from
each take, parsed by `animation/import/clips.ts`; null (absent) when every value is the default.

***

### clusters

```ts
clusters: ClusterSettings | null;
```

Defined in: [src/engine/scene/importSettings.ts:284](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L284)

Models (ADR 0781 §1): meshes built into a cluster DAG and drawn by the GPU-culled cluster pipeline; null (absent) for none.

***

### compression

```ts
compression: TextureCompression;
```

Defined in: [src/engine/scene/importSettings.ts:226](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L226)

***

### distanceField

```ts
distanceField: DistanceFieldSetting;
```

Defined in: [src/engine/scene/importSettings.ts:286](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L286)

Models (ADR 0784 §1): how each static mesh's distance field is built, or `"off"` (the meshes stay out of the field).

***

### encoding

```ts
encoding: SidecarEncoding | null;
```

Defined in: [src/engine/scene/importSettings.ts:257](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L257)

Audio (ADR 0351 §2): the file's encoding overrides and profile; null (absent) when it inherits everything.

***

### facing

```ts
facing: ModelFacing;
```

Defined in: [src/engine/scene/importSettings.ts:265](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L265)

Models (ADR 0164): the file's +Z faces forward (x mirrored) or back (z mirrored).

***

### filter

```ts
filter: TextureFilter;
```

Defined in: [src/engine/scene/importSettings.ts:221](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L221)

***

### flipbooks

```ts
flipbooks: ImportSectionValue<"flipbooks">;
```

Defined in: [src/engine/scene/importSettings.ts:241](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L241)

Images (ADR 0371): flipbooks by name, each a clip `image.png#Flip/<name>` over the named slices (`animation/sprites/sidecar.ts`).

***

### generated

```ts
generated: GeneratedProvenance | null;
```

Defined in: [src/engine/scene/importSettings.ts:259](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L259)

Audio (ADR 0360 §6): where a baked sample came from (generator, patch hash, seed, variation); null (absent) otherwise.

***

### impostor

```ts
impostor: ImpostorSettings | null;
```

Defined in: [src/engine/scene/importSettings.ts:282](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L282)

Models (ADR 0770 §1): the octahedral impostor baked as the last LOD level; null (absent) for none.

***

### lightmapUVs

```ts
lightmapUVs: LightmapUvSetting;
```

Defined in: [src/engine/scene/importSettings.ts:280](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L280)

Models (ADR 0690 §2): the second UV set lightmaps use.

***

### lod

```ts
lod: LodSettings | null;
```

Defined in: [src/engine/scene/importSettings.ts:276](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L276)

Models (ADR 0542 §1): how LOD levels are generated; null (absent) for none.

***

### loopEnd

```ts
loopEnd: number | null;
```

Defined in: [src/engine/scene/importSettings.ts:247](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L247)

Audio (ADR 0158 §4): the loop region's end in seconds (exclusive), or null to use the file's own.

***

### loopStart

```ts
loopStart: number | null;
```

Defined in: [src/engine/scene/importSettings.ts:245](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L245)

Audio (ADR 0158 §4): the loop region's start in seconds, or null to use the file's own. Wins over the file.

***

### materials

```ts
materials: Record<string, string>;
```

Defined in: [src/engine/scene/importSettings.ts:269](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L269)

Models (ADR 0089): a material asset (`asset:` path) drawn in place of each of the model's own materials, by the material's name.

***

### maxSize

```ts
maxSize: number;
```

Defined in: [src/engine/scene/importSettings.ts:225](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L225)

Largest side in pixels; 0 = no limit (ADR 0115).

***

### mipmaps

```ts
mipmaps: boolean;
```

Defined in: [src/engine/scene/importSettings.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L223)

***

### normalMapGreen

```ts
normalMapGreen: "up" | "down";
```

Defined in: [src/engine/scene/importSettings.ts:239](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L239)

Images (ADR 0414): the normal map's green channel points up (OpenGL, default) or down (DirectX).

***

### normals

```ts
normals: ModelNormals;
```

Defined in: [src/engine/scene/importSettings.ts:263](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L263)

***

### occluder

```ts
occluder: OccluderSetting;
```

Defined in: [src/engine/scene/importSettings.ts:278](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L278)

Models (ADR 0543 §3): the occluder stand-in, beside `lod`.

***

### pivot

```ts
pivot: [number, number];
```

Defined in: [src/engine/scene/importSettings.ts:231](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L231)

***

### pivots

```ts
pivots: ModelPivots;
```

Defined in: [src/engine/scene/importSettings.ts:267](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L267)

Models (ADR 0118): one mesh referenced on its own (`m.glb#Wheel`) is in its node's space ("node") or the model's ("model").

***

### pixelsPerUnit

```ts
pixelsPerUnit: number;
```

Defined in: [src/engine/scene/importSettings.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L220)

***

### platforms

```ts
platforms: Partial<Record<ImportPlatform, PlatformOverrides>>;
```

Defined in: [src/engine/scene/importSettings.ts:230](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L230)

Per-platform overrides of the image settings above; applied by `resolveImportSettings`.

***

### sample

```ts
sample: SampleEdits | null;
```

Defined in: [src/engine/scene/importSettings.ts:255](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L255)

Audio (ADR 0342): the sample's non-destructive edits (loops, markers, trim, tempo, root, normalisation, baked
effects…), parsed by `audio/sample/format.ts`; null (absent) for a file nobody edited. When present its `loops`
replace `loopStart`/`loopEnd` (`sampleEditsFromSidecar`).

***

### scale

```ts
scale: number;
```

Defined in: [src/engine/scene/importSettings.ts:261](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L261)

Models (ADR 0044): multiplies the model's size.

***

### secondaryTextures

```ts
secondaryTextures: Record<string, string>;
```

Defined in: [src/engine/scene/importSettings.ts:237](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L237)

Images (ADR 0414): textures laid out like this one, by name (`normalMap`, `maskMap`; others are kept for shader
graph sprite targets), as `asset:` paths. Every slice samples them at its own UV.

***

### sourceSize

```ts
sourceSize: [number, number] | null;
```

Defined in: [src/engine/scene/importSettings.ts:228](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L228)

Images in a game build (ADR 0119): the authored size `[width, height]` of an image the export shrank, so sprites, tiles and slices keep their authored size. Never written by the editor.

***

### sprites

```ts
sprites: SpriteSlice[];
```

Defined in: [src/engine/scene/importSettings.ts:232](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L232)

***

### stream

```ts
stream: boolean;
```

Defined in: [src/engine/scene/importSettings.ts:243](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L243)

***

### unknownKeys?

```ts
unknownKeys?: Readonly<Record<string, unknown>>;
```

Defined in: [src/engine/scene/importSettings.ts:291](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L291)

Top-level keys this engine doesn't know (a newer engine's, a tool's), kept as written so rewriting the sidecar
doesn't lose them (ADR 0574); written back after the known keys. Absent when there are none.

***

### upAxis

```ts
upAxis: ModelUpAxis;
```

Defined in: [src/engine/scene/importSettings.ts:262](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L262)

***

### volume

```ts
volume: number;
```

Defined in: [src/engine/scene/importSettings.ts:242](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L242)

***

### wrap

```ts
wrap: TextureWrap;
```

Defined in: [src/engine/scene/importSettings.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L222)
