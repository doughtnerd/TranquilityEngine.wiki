# Interface: FieldEncoding

Defined in: [src/engine/net/codec.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/codec.ts#L54)

Per-field encoding options, from `FieldOptions` or a data component's replication settings.

## Properties

### quantize?

```ts
quantize?: number;
```

Defined in: [src/engine/net/codec.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/codec.ts#L56)

Round to this step and send as an integer (e.g. 0.01). Omitted: full precision.
