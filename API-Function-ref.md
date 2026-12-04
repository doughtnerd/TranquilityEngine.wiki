# Function: ref()

## Call Signature

```ts
function ref<C>(target): RefType<C>;
```

Defined in: [src/engine/core/layout/types.ts:121](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L121)

A reference field (ADR 0683): `ref(GameObject)` holds a node, `ref(Hud)` a node and reads its `Hud` (attached, or on
one of its component nodes). Stored as the node's slot and generation, so it reads `null` once the node is gone,
even if its slot is reused. A reference points into its own World.

### Type Parameters

#### C

`C` *extends* [`RefTarget`](API-Type-RefTarget)

### Parameters

#### target

`C`

### Returns

[`RefType`](API-Interface-RefType)\<`C`\>

## Call Signature

```ts
function ref(nodeId): RefJSON;
```

Defined in: [src/engine/core/layout/types.ts:123](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L123)

The plain form of a reference to the node with scene id `nodeId`, for scene files and builders: `{ "$node": nodeId }`.

### Parameters

#### nodeId

`string`

### Returns

[`RefJSON`](API-Type-RefJSON)
