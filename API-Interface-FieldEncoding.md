# Interface: FieldEncoding

Defined in: [src/engine/net/codec.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/codec.ts#L55)

Per-field encoding options, from `FieldOptions` or a data component's replication settings.

## Properties

### quantize?

```ts
quantize?: number;
```

Defined in: [src/engine/net/codec.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/codec.ts#L57)

Round to this step and send as an integer (e.g. 0.01). Omitted: full precision.
