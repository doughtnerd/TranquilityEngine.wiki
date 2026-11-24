# Type Alias: TimelineWrapMode

```ts
type TimelineWrapMode = "hold" | "loop" | "none";
```

Defined in: [src/plugins/animation/runtime/types.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L36)

What a `TimelineDirector` does at the timeline's end (ADR 0372): stay on the last frame, loop, or stop and reset.
