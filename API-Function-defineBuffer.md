# Function: defineBuffer()

```ts
function defineBuffer<T>(id): BufferDef<T>;
```

Defined in: [src/engine/core/data.ts:207](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L207)

Declare a per-frame buffer.

```ts
export const DamageEvents = defineBuffer<{ target: GameObject; amount: number }>("game.Damage");
DamageEvents.push({ target, amount: 5 });
for (const e of DamageEvents.read()) { ... }
```

## Type Parameters

### T

`T`

## Parameters

### id

`string`

## Returns

[`BufferDef`](API-Interface-BufferDef)\<`T`\>
