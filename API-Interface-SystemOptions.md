# Interface: SystemOptions

Defined in: [src/engine/core/systemDecorators.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L28)

Options of `@system` and `@systemGroup`.

## Properties

### worlds?

```ts
readonly worlds?: readonly WorldTag[];
```

Defined in: [src/engine/core/systemDecorators.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L30)

Tags of the Worlds it runs in (ADR 0032; `"*"`: every World). Systems default to `["default", "local"]`, groups to every World.
