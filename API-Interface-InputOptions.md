# Interface: InputOptions

Defined in: [src/engine/net/messages.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L63)

Options for `defineInput`.

## Properties

### encoding?

```ts
readonly encoding?: Readonly<Record<string, {
  quantize?: number;
}>>;
```

Defined in: [src/engine/net/messages.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L71)

Per-field wire encoding, replication's vocabulary (ADR 0337): `{ x: { quantize: 1 / 127 } }` sends `x` as
whole steps of 1/127. Values are rounded to the step when written, so the client's own copy (and its
prediction) is what the server receives.

***

### redundancy?

```ts
readonly redundancy?: number;
```

Defined in: [src/engine/net/messages.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L65)

Past ticks' inputs sent again with each tick's, so a lost packet doesn't lose input. Default 3.
