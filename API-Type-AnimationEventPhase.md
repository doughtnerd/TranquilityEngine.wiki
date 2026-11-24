# Type Alias: AnimationEventPhase

```ts
type AnimationEventPhase = "instant" | "begin" | "tick" | "end";
```

Defined in: [src/plugins/animation/runtime/buffers.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L12)

Which call of a notify a record is (ADR 0372): a one-off notify, or a notify state's begin, each frame inside it, and end.
