# Interface: ComponentOptions

Defined in: [src/engine/core/registry.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/registry.ts#L195)

Options on a registered component class (ADR 0033).

## Properties

### worlds?

```ts
worlds?: readonly WorldTag[];
```

Defined in: [src/engine/core/registry.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/registry.ts#L200)

Tags of the Worlds this component exists in (client-only, server-only…). In other Worlds it
isn't created when a scene loads. Default: every World (T11).
