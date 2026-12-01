# Type Alias: RebindCancelReason

```ts
type RebindCancelReason = "cancel" | "timeout" | "replaced";
```

Defined in: [src/engine/input/rebind.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L47)

Why a rebind was canceled: the player pressed the cancel control (`cancel`), it timed out
(`timeout`), or another rebind for the player replaced it (`replaced`).
