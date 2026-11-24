# Interface: UIListOptions\<T\>

Defined in: [src/engine/ui/UIDocument.ts:391](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L391)

## Type Parameters

### T

`T`

## Properties

### key?

```ts
key?: keyof T | ((item, index) => unknown);
```

Defined in: [src/engine/ui/UIDocument.ts:393](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L393)

How rows are matched to items when `list()` is called again: a field name, or a function. Default: the index.
