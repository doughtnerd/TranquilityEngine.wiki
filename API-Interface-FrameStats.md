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
