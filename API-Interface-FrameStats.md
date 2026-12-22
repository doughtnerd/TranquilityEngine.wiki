# Interface: FrameStats

Defined in: [src/engine/render/frameStats.ts:5](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L5)

Frame statistics (ADR 0780 §3.3): one public, read-only object the renderer refreshes each frame, read as
`Graphics.frameStats` by games, the editor's Stats readout and the night-city benchmark. Reused, never reallocated.

## Properties

### backend

```ts
readonly backend: "none" | "webgpu" | "webgl2";
```

Defined in: [src/engine/render/frameStats.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L40)

***

### clusterInstances

```ts
readonly clusterInstances: number;
```

Defined in: [src/engine/render/frameStats.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L46)

Cluster mesh instances with at least one cluster drawn, summed over the frame's views (camera and shadow; an
instance in two views counts twice). These three cluster counters (ADR 0788) are read back from the GPU, so they lag
the frame by 2–3 frames; they are 0 where clusters don't draw (WebGL2, a headless game, `Graphics.clusters` off).

***

### clusters

```ts
readonly clusters: number;
```

Defined in: [src/engine/render/frameStats.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L48)

Clusters drawn, over the frame's views (lags 2–3 frames; see `clusterInstances`).

***

### clusterTriangles

```ts
readonly clusterTriangles: number;
```

Defined in: [src/engine/render/frameStats.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L50)

Triangles drawn through clusters, over the frame's views (lags 2–3 frames; see `clusterInstances`).

***

### cpuMs

```ts
readonly cpuMs: number;
```

Defined in: [src/engine/render/frameStats.ts:7](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L7)

The renderer's own frame work, frame start to submit, on its thread (ms).

***

### drawCalls

```ts
readonly drawCalls: number;
```

Defined in: [src/engine/render/frameStats.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L31)

Draw calls in every pass this frame.

***

### frameMs

```ts
readonly frameMs: number;
```

Defined in: [src/engine/render/frameStats.ts:11](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L11)

Time since the previous frame (ms).

***

### gpuMs

```ts
readonly gpuMs: number;
```

Defined in: [src/engine/render/frameStats.ts:9](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L9)

GPU time (WebGPU timestamps or a WebGL timer query), or NaN when unavailable (ms).

***

### internalHeight

```ts
readonly internalHeight: number;
```

Defined in: [src/engine/render/frameStats.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L35)

***

### internalWidth

```ts
readonly internalWidth: number;
```

Defined in: [src/engine/render/frameStats.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L34)

***

### lightCountersLate

```ts
readonly lightCountersLate: number;
```

Defined in: [src/engine/render/frameStats.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L70)

Frames between the frame the many-lights GPU counters describe and this one.

***

### lightEnergy

```ts
readonly lightEnergy: number;
```

Defined in: [src/engine/render/frameStats.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L66)

The mean luminance of the sampled lights' lighting (pre-exposed, diffuse and specular, over the internal viewport),
summed over the views; measured only while read: the first read after a quiet spell gives 0, then the value a few
frames on (lags; see `sampledLights`).

***

### lightGridIndices

```ts
readonly lightGridIndices: number;
```

Defined in: [src/engine/render/frameStats.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L58)

Light indices the many-lights grid stored, summed over the frame's views (lags; see `sampledLights`).

***

### lightPagesRequested

```ts
readonly lightPagesRequested: number;
```

Defined in: [src/engine/render/frameStats.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L60)

Virtual shadow map pages the sampled lights' rays requested, summed over the views (lags; see `sampledLights`).

***

### lightReferenceFrames

```ts
readonly lightReferenceFrames: number;
```

Defined in: [src/engine/render/frameStats.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L68)

Frames the many-lights reference mode has accumulated on a still camera (0 out of it; up to 64).

***

### outputHeight

```ts
readonly outputHeight: number;
```

Defined in: [src/engine/render/frameStats.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L37)

***

### outputWidth

```ts
readonly outputWidth: number;
```

Defined in: [src/engine/render/frameStats.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L36)

***

### passesMs

```ts
readonly passesMs: number;
```

Defined in: [src/engine/render/frameStats.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L25)

***

### pipelinesMade

```ts
readonly pipelinesMade: number;
```

Defined in: [src/engine/render/frameStats.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L29)

***

### prepareMs

```ts
readonly prepareMs: number;
```

Defined in: [src/engine/render/frameStats.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L24)

***

### sampledLights

```ts
readonly sampledLights: number;
```

Defined in: [src/engine/render/frameStats.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L56)

Local lights sampled per pixel this frame (rows of the many-lights light table, ADR 0783). These six many-lights
counters are 0 where the pass doesn't run (WebGL2, `Graphics.manyLights` off, a tier without it, a headless game);
all but this one and `lightReferenceFrames` are read back from the GPU and lag the frame by `lightCountersLate`.

***

### scale

```ts
readonly scale: number;
```

Defined in: [src/engine/render/frameStats.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L39)

Internal ÷ output, per axis (1 without upscaling).

***

### shadersMade

```ts
readonly shadersMade: number;
```

Defined in: [src/engine/render/frameStats.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L28)

Shader programs created during the frame, and pipelines made in a draw that waited for them (each stalls the frame).

***

### submitMs

```ts
readonly submitMs: number;
```

Defined in: [src/engine/render/frameStats.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L26)

***

### syncMs

```ts
readonly syncMs: number;
```

Defined in: [src/engine/render/frameStats.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L18)

Where `cpuMs` went (ms; ADR 0821, gap 20, as Unreal's `stat unit` splits a frame): mirroring the World into the
renderer (`syncMs`); planning the frame, each view's visibility, probe captures and the warm-up's batch
(`prepareMs`); the frame's passes, encoding every draw (`passesMs`); and the end of the frame, its submit and
present (`submitMs`). A call that waits for the GPU process shows in the part that made it.

***

### syncParts

```ts
readonly syncParts: string;
```

Defined in: [src/engine/render/frameStats.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L23)

The three longest parts of a sync of 8 ms or more, as "meshes 98 · lighting 6 · cameras 3" (ms): a render feature
by its name, or one of the renderer's own steps. Empty for a quicker sync.

***

### triangles

```ts
readonly triangles: number;
```

Defined in: [src/engine/render/frameStats.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L33)

Triangles in every pass this frame.
