# Type Alias: UINavigationMode

```ts
type UINavigationMode = "auto" | "explicit" | "none";
```

Defined in: [src/engine/ui/components.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L61)

How `navigate` leaves a focusable element (ADR 0340): `auto` takes its explicit neighbours, else the
spatial search; `explicit` only its neighbours; `none` neither.
