# Function: list()

```ts
function list<E>(element, capacity): ListType<E>;
```

Defined in: [src/engine/core/layout/types.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L137)

A list field of up to `capacity` elements of `element` (any field type: numbers, booleans, strings, nested objects,
lists). Pushing past capacity drops the element and warns once.

## Type Parameters

### E

`E` *extends* [`DataFieldType`](API-Type-DataFieldType)

## Parameters

### element

`E`

### capacity

`number`

## Returns

[`ListType`](API-Interface-ListType)\<`E`\>
