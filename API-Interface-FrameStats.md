# Interface: FrameStats

Defined in: [src/engine/render/frameStats.ts:5](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L5)

Frame statistics (ADR 0780 §3.3): one public, read-only object the renderer refreshes each frame, read as
`Graphics.frameStats` by games, the editor's Stats readout and the night-city benchmark. Reused, never reallocated.

## Properties

### backend

```ts
readonly backend: "none" | "webgpu" | "webgl2";
```

Defined in: [src/engine/render/frameStats.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L22)

***

### clusterInstances

```ts
readonly clusterInstances: number;
```

Defined in: [src/engine/render/frameStats.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L28)

Cluster mesh instances with at least one cluster drawn, summed over the frame's views (camera and shadow; an
instance in two views counts twice). These three cluster counters (ADR 0788) are read back from the GPU, so they lag
the frame by 2–3 frames; they are 0 where clusters don't draw (WebGL2, a headless game, `Graphics.clusters` off).

***

### clusters

```ts
readonly clusters: number;
```

Defined in: [src/engine/render/frameStats.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L30)

Clusters drawn, over the frame's views (lags 2–3 frames; see `clusterInstances`).

***

### clusterTriangles

```ts
readonly clusterTriangles: number;
```

Defined in: [src/engine/render/frameStats.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L32)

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

Defined in: [src/engine/render/frameStats.ts:13](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L13)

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

Defined in: [src/engine/render/frameStats.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L17)

***

### internalWidth

```ts
readonly internalWidth: number;
```

Defined in: [src/engine/render/frameStats.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L16)

***

### lightCountersLate

```ts
readonly lightCountersLate: number;
```

Defined in: [src/engine/render/frameStats.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L52)

Frames between the frame the many-lights GPU counters describe and this one.

***

### lightEnergy

```ts
readonly lightEnergy: number;
```

Defined in: [src/engine/render/frameStats.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L48)

The mean luminance of the sampled lights' lighting (pre-exposed, diffuse and specular, over the internal viewport),
summed over the views; measured only while read: the first read after a quiet spell gives 0, then the value a few
frames on (lags; see `sampledLights`).

***

### lightGridIndices

```ts
readonly lightGridIndices: number;
```

Defined in: [src/engine/render/frameStats.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L40)

Light indices the many-lights grid stored, summed over the frame's views (lags; see `sampledLights`).

***

### lightPagesRequested

```ts
readonly lightPagesRequested: number;
```

Defined in: [src/engine/render/frameStats.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L42)

Virtual shadow map pages the sampled lights' rays requested, summed over the views (lags; see `sampledLights`).

***

### lightReferenceFrames

```ts
readonly lightReferenceFrames: number;
```

Defined in: [src/engine/render/frameStats.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L50)

Frames the many-lights reference mode has accumulated on a still camera (0 out of it; up to 64).

***

### outputHeight

```ts
readonly outputHeight: number;
```

Defined in: [src/engine/render/frameStats.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L19)

***

### outputWidth

```ts
readonly outputWidth: number;
```

Defined in: [src/engine/render/frameStats.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L18)

***

### sampledLights

```ts
readonly sampledLights: number;
```

Defined in: [src/engine/render/frameStats.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L38)

Local lights sampled per pixel this frame (rows of the many-lights light table, ADR 0783). These six many-lights
counters are 0 where the pass doesn't run (WebGL2, `Graphics.manyLights` off, a tier without it, a headless game);
all but this one and `lightReferenceFrames` are read back from the GPU and lag the frame by `lightCountersLate`.

***

### scale

```ts
readonly scale: number;
```

Defined in: [src/engine/render/frameStats.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L21)

Internal ÷ output, per axis (1 without upscaling).

***

### triangles

```ts
readonly triangles: number;
```

Defined in: [src/engine/render/frameStats.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/frameStats.ts#L15)

Triangles in every pass this frame.
