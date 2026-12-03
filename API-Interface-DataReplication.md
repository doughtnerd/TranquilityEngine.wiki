# Interface: DataReplication

Defined in: [src/engine/net/replication.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/replication.ts#L49)

Replicate a data component's fields on replicated nodes. Fields are named by top-level name or by path through
nested objects (`"hull"` or `"hull.hp"`, ADR 0680); a name covers every leaf under it.

## Properties

### encoding?

```ts
encoding?: Readonly<Record<string, FieldEncoding>>;
```

Defined in: [src/engine/net/replication.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/replication.ts#L55)

Per-field encoding (quantization of `f32` leaves; a name's step applies to the `f32` leaves under it).

***

### fields?

```ts
fields?: readonly string[];
```

Defined in: [src/engine/net/replication.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/replication.ts#L51)

Fields to send. Default: all.

***

### predicted?

```ts
predicted?: readonly string[];
```

Defined in: [src/engine/net/replication.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/replication.ts#L53)

Fields the owning client predicts and rolls back (T13).
