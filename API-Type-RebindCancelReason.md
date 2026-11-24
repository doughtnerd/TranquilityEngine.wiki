# Type Alias: RebindCancelReason

```ts
type RebindCancelReason = "cancel" | "timeout" | "replaced";
```

Defined in: [src/engine/input/rebind.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L40)

Why a rebind was canceled: the player pressed the cancel control (`cancel`), it timed out
(`timeout`), or another rebind for the player replaced it (`replaced`).
