# Type Alias: UpscaleMode

```ts
type UpscaleMode = "nativeAA" | "quality" | "balanced" | "performance" | "ultraPerformance";
```

Defined in: [src/engine/core/graphics.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L34)

Temporal upscaling (ADR 0780 §1.2): a `taa` tier's cameras render at an internal resolution that the upscaler (FSR 2.2's
algorithm) reconstructs to the output. `nativeAA` renders every pixel (anti-aliasing only); the others draw 1/1.5,
1/1.7, 1/2 and 1/3 of each axis (FSR 2's ratios). The ratios, jitter and mip bias are `render/upscaling.ts`.
