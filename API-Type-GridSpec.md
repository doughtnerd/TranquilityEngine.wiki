# Type Alias: GridSpec

```ts
type GridSpec = 
  | "beat"
  | "bar"
  | {
  every: "beat" | "bar";
  n: number;
};
```

Defined in: [src/engine/audio/musicTypes.ts:13](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L13)

`"beat"`, `"bar"`, or every n-th: `{ every: "bar", n: 2 }` (n 2..64). Wwise's grid; FMOD's quantisation.
