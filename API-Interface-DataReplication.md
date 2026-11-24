# Interface: DataReplication

Defined in: [src/engine/net/replication.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/replication.ts#L45)

Replicate a data component's fields on replicated nodes.

## Properties

### encoding?

```ts
encoding?: Readonly<Record<string, FieldEncoding>>;
```

Defined in: [src/engine/net/replication.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/replication.ts#L51)

Per-field encoding (quantization).

***

### fields?

```ts
fields?: readonly string[];
```

Defined in: [src/engine/net/replication.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/replication.ts#L47)

Fields to send. Default: all.

***

### predicted?

```ts
predicted?: readonly string[];
```

Defined in: [src/engine/net/replication.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/replication.ts#L49)

Fields the owning client predicts and rolls back (T13).
