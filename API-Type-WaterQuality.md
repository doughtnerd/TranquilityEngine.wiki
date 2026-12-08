# Type Alias: WaterQuality

```ts
type WaterQuality = "low" | "medium" | "high";
```

Defined in: [src/engine/core/graphics.ts:116](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L116)

Water interaction quality (ADR 0663 §4): how large and fine the wake field around the camera is, how many moving
bodies press into it, whether contact foam reads the scene depth, how many wall impact points are checked, and how
many wakes beyond the field are drawn as trails (ADR 0459).
