# Interface: ListView\<E\>

Defined in: [src/engine/core/layout/types.ts:240](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L240)

A list field's view: array-like, reused (never made again per row). Iterating it reuses one iterator object.

## Extends

- `Iterable`\<[`DataFieldValue`](API-Type-DataFieldValue)\<`E`\>\>

## Type Parameters

### E

`E` *extends* [`DataFieldType`](API-Type-DataFieldType) = [`DataFieldType`](API-Type-DataFieldType)

## Indexable

```ts
[index: number]: DataFieldValue<E>
```

An element (`undefined` past `length`). Assigning one in use writes it.

## Properties

### capacity

```ts
readonly capacity: number;
```

Defined in: [src/engine/core/layout/types.ts:244](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L244)

Elements it holds at most.

***

### length

```ts
readonly length: number;
```

Defined in: [src/engine/core/layout/types.ts:242](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L242)

Elements in use.

## Methods

### \[iterator\]()

```ts
[iterator](): Iterator<DataFieldValue<E>, any, any>;
```

Defined in: [node\_modules/typescript/lib/lib.es2015.iterable.d.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/node_modules/typescript/lib/lib.es2015.iterable.d.ts#L49)

#### Returns

`Iterator`\<[`DataFieldValue`](API-Type-DataFieldValue)\<`E`\>, `any`, `any`\>

#### Inherited from

`Iterable.[iterator]`

***

### clear()

```ts
clear(): void;
```

Defined in: [src/engine/core/layout/types.ts:252](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L252)

Empty the list.

#### Returns

`void`

***

### push()

```ts
push(value): boolean;
```

Defined in: [src/engine/core/layout/types.ts:248](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L248)

Append `value`; past capacity it's dropped (warned once) and this returns false.

#### Parameters

##### value

[`DataFieldInit`](API-Type-DataFieldInit)\<`E`\>

#### Returns

`boolean`

***

### set()

```ts
set(index, value): void;
```

Defined in: [src/engine/core/layout/types.ts:250](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L250)

Write element `index` (which must be in use).

#### Parameters

##### index

`number`

##### value

[`DataFieldInit`](API-Type-DataFieldInit)\<`E`\>

#### Returns

`void`
