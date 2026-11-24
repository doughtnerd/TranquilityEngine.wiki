# Type Alias: MusicSeekResult

```ts
type MusicSeekResult = 
  | {
  ok: true;
  time: number;
}
  | {
  ok: false;
  permanent: boolean;
  reason: "invalid" | "notPlaying" | "neverFits" | "poolFull";
};
```

Defined in: [src/engine/audio/musicTypes.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L23)

The result of `handle.music.seek`: the planned heard landing time (seconds), or a refusal. A permanent refusal
(invalid position or segment, not playing, never fits the pool) is final; a temporary one (no free rings) is retried
each display frame until the target changes.
