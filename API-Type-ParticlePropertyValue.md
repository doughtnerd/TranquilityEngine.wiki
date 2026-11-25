# Type Alias: ParticlePropertyValue

```ts
type ParticlePropertyValue = 
  | number
  | readonly number[]
  | string
  | boolean
| Record<string, unknown>;
```

Defined in: [src/engine/render/components.ts:786](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L786)

A value for an effect's exposed property (ADR 0060): a number, a vector or colour as numbers, a `#rrggbb[aa]` colour, or a curve, gradient or texture value as in the effect file.
