# Interface: FrameStats

Defined in: [src/engine/render/frameStats.ts:7](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L7)

Frame statistics (ADR 0780 §3.3): one public, read-only object the renderer refreshes each frame, read as
`Graphics.frameStats` by games, the editor's Stats readout and the night-city benchmark. Reused, never reallocated.

## Properties

### backend

```ts
readonly backend: "none" | "webgpu" | "webgl2";
```

Defined in: [src/engine/render/frameStats.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L71)

***

### clusterInstances

```ts
readonly clusterInstances: number;
```

Defined in: [src/engine/render/frameStats.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L77)

Cluster mesh instances with at least one cluster drawn, summed over the frame's views (camera and shadow; an
instance in two views counts twice). These three cluster counters (ADR 0788) are read back from the GPU, so they lag
the frame by 2–3 frames; they are 0 where clusters don't draw (WebGL2, a headless game, `Graphics.clusters` off).

***

### clusters

```ts
readonly clusters: number;
```

Defined in: [src/engine/render/frameStats.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L79)

Clusters drawn, over the frame's views (lags 2–3 frames; see `clusterInstances`).

***

### clusterTriangles

```ts
readonly clusterTriangles: number;
```

Defined in: [src/engine/render/frameStats.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L81)

Triangles drawn through clusters, over the frame's views (lags 2–3 frames; see `clusterInstances`).

***

### coreSeamMs

```ts
readonly coreSeamMs: number;
```

Defined in: [src/engine/render/frameStats.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L57)

A developer stat (ms; ADR 0831): the CPU time, on the renderer's thread, of the render core's seams in the frame,
summed over them. With `Graphics.renderCore.cascades` (ADR 0829) on, the core draws shadow casters at points in the
middle of the frame (a seam: one before the sun's cascaded shadow pass, one after it); a seam's time runs from its
decision whether the core draws (which batches the core holds) through ending the renderer's open GPU work, the
core's encoding and submit of its passes, to handing the frame back to the shadow pass. Building the core's lists for
those passes is not in it (that is in `drawListsMs`). Counted inside `passesMs`, not beside it. 0 in a frame in
which no seam ran (the core's seams decided against, or the switch off).

***

### cpuMs

```ts
readonly cpuMs: number;
```

Defined in: [src/engine/render/frameStats.ts:9](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L9)

The renderer's own frame work, frame start to submit, on its thread (ms).

***

### drawCalls

```ts
readonly drawCalls: number;
```

Defined in: [src/engine/render/frameStats.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L62)

Draw calls in every pass this frame.

***

### drawListsMs

```ts
readonly drawListsMs: number;
```

Defined in: [src/engine/render/frameStats.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L47)

Of that time, what went into building the frame's draw lists (ms; ADR 0830): each view's and each shadow pass's
instance lists and their buffers, and the virtual shadow maps' caster table. It is counted inside `prepareMs` and
`passesMs`, not beside them, and is measured the same way whether the TypeScript renderer or the render core
(`Graphics.renderCore`, ADR 0829) built them. 0 on a frame that built none.

***

### frameMs

```ts
readonly frameMs: number;
```

Defined in: [src/engine/render/frameStats.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L25)

Time since the previous frame (ms).

***

### gpuMs

```ts
readonly gpuMs: number;
```

Defined in: [src/engine/render/frameStats.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L15)

GPU time (WebGPU timestamps or a WebGL timer query), or NaN when unavailable (ms). A browser may round WebGPU
timestamps (Chrome: to 100 µs, unless its WebGPU developer features are on), so a small pass can read 0 and is
still timed.

***

### internalHeight

```ts
readonly internalHeight: number;
```

Defined in: [src/engine/render/frameStats.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L66)

***

### internalWidth

```ts
readonly internalWidth: number;
```

Defined in: [src/engine/render/frameStats.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L65)

***

### lightCountersLate

```ts
readonly lightCountersLate: number;
```

Defined in: [src/engine/render/frameStats.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L101)

Frames between the frame the many-lights GPU counters describe and this one.

***

### lightEnergy

```ts
readonly lightEnergy: number;
```

Defined in: [src/engine/render/frameStats.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L97)

The mean luminance of the sampled lights' lighting (pre-exposed, diffuse and specular, over the internal viewport),
summed over the views; measured only while read: the first read after a quiet spell gives 0, then the value a few
frames on (lags; see `sampledLights`).

***

### lightGridIndices

```ts
readonly lightGridIndices: number;
```

Defined in: [src/engine/render/frameStats.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L89)

Light indices the many-lights grid stored, summed over the frame's views (lags; see `sampledLights`).

***

### lightPagesRequested

```ts
readonly lightPagesRequested: number;
```

Defined in: [src/engine/render/frameStats.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L91)

Virtual shadow map pages the sampled lights' rays requested, summed over the views (lags; see `sampledLights`).

***

### lightReferenceFrames

```ts
readonly lightReferenceFrames: number;
```

Defined in: [src/engine/render/frameStats.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L99)

Frames the many-lights reference mode has accumulated on a still camera (0 out of it; up to 64).

***

### outputHeight

```ts
readonly outputHeight: number;
```

Defined in: [src/engine/render/frameStats.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L68)

***

### outputWidth

```ts
readonly outputWidth: number;
```

Defined in: [src/engine/render/frameStats.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L67)

***

### passesMs

```ts
readonly passesMs: number;
```

Defined in: [src/engine/render/frameStats.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L39)

***

### passMs

```ts
readonly passMs: Readonly<Record<string, number>> | null;
```

Defined in: [src/engine/render/frameStats.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L23)

The GPU time of each render and compute pass of a frame, by name, in ms (ADR 0825; Unreal's `stat gpu`): a frame
graph task's name, with a kernel's or pass's own label after it (`giTrace / gi.trace`), passes of one name summed,
a compute pass one entry per kernel. Null where `gpuMs` is NaN: no timestamp queries (WebGL2, an adapter without
`timestamp-query`), or no frame measured yet. Like `gpuMs` it is read a few frames late and times the GPU only
while it is read; the record is reused (a name keeps its key, at 0 when its pass didn't run), so copy what you keep.

***

### pipelinesMade

```ts
readonly pipelinesMade: number;
```

Defined in: [src/engine/render/frameStats.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L60)

***

### prepareMs

```ts
readonly prepareMs: number;
```

Defined in: [src/engine/render/frameStats.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L38)

***

### sampledLights

```ts
readonly sampledLights: number;
```

Defined in: [src/engine/render/frameStats.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L87)

Local lights sampled per pixel this frame (rows of the many-lights light table, ADR 0783). These six many-lights
counters are 0 where the pass doesn't run (WebGL2, `Graphics.manyLights` off, a tier without it, a headless game);
all but this one and `lightReferenceFrames` are read back from the GPU and lag the frame by `lightCountersLate`.

***

### scale

```ts
readonly scale: number;
```

Defined in: [src/engine/render/frameStats.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L70)

Internal ÷ output, per axis (1 without upscaling).

***

### shadersMade

```ts
readonly shadersMade: number;
```

Defined in: [src/engine/render/frameStats.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L59)

Shader programs created during the frame, and pipelines made in a draw that waited for them (each stalls the frame).

***

### submitMs

```ts
readonly submitMs: number;
```

Defined in: [src/engine/render/frameStats.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L40)

***

### syncMs

```ts
readonly syncMs: number;
```

Defined in: [src/engine/render/frameStats.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L32)

Where `cpuMs` went (ms; ADR 0821, gap 20, as Unreal's `stat unit` splits a frame): mirroring the World into the
renderer (`syncMs`); planning the frame, each view's visibility, probe captures and the warm-up's batch
(`prepareMs`); the frame's passes, encoding every draw (`passesMs`); and the end of the frame, its submit and
present (`submitMs`). A call that waits for the GPU process shows in the part that made it.

***

### syncParts

```ts
readonly syncParts: string;
```

Defined in: [src/engine/render/frameStats.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L37)

The three longest parts of a sync of 8 ms or more, as "meshes 98 · lighting 6 · cameras 3" (ms): a render feature
by its name, or one of the renderer's own steps. Empty for a quicker sync.

***

### triangles

```ts
readonly triangles: number;
```

Defined in: [src/engine/render/frameStats.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L64)

Triangles in every pass this frame.
