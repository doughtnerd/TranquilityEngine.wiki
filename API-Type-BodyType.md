# Type Alias: BodyType

```ts
type BodyType = "dynamic" | "kinematic" | "static";
```

Defined in: [src/engine/physics/types.ts:6](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/physics/types.ts#L6)

Types shared by the 2D and 3D physics plugins (ADR 0045, 0135). They stay in core so neither plugin
imports the other; `myco` exports them through the physics plugins' runtime halves.
