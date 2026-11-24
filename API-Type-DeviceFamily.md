# Type Alias: DeviceFamily

```ts
type DeviceFamily = 
  | "keyboard"
  | "pointer"
  | "xbox"
  | "playstation"
  | "switch"
  | "generic"
  | "touch"
  | "pen";
```

Defined in: [src/engine/input/controls.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/controls.ts#L35)

A device family: what kind of device, for prompts (ADR 0337) and per-family bindings.
