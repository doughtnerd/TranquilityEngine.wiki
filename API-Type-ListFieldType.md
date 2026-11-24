# Type Alias: ListFieldType

```ts
type ListFieldType = readonly [ScalarFieldType];
```

Defined in: [src/engine/core/registry.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/registry.ts#L38)

A list field (ADR 0042): the item type in brackets, `@field([Number])`, `@field([Vector2])`,
`@field([GameObject])`. The value is a plain array; scene files store a JSON array of items in
their usual form. Lists don't nest.
