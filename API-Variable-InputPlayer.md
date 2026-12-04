# Variable: InputPlayer

```ts
const InputPlayer: DataComponentDef<{
  index: ScalarType<"i32">;
  joinState: ScalarType<"u8">;
  lastFamily: ScalarType<"u8">;
}, "inputPlayer">;
```

Defined in: [src/engine/input/players.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/players.ts#L26)

A player. `lastFamily` is the `DEVICE_FAMILIES` index of the device that last performed an action (prompts).
