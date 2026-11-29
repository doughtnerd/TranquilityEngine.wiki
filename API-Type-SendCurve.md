# Type Alias: SendCurve

```ts
type SendCurve = Curve;
```

Defined in: [src/plugins/audio/runtime/backendSeam.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backendSeam.ts#L75)

ADR 0162 §1.1 (K0): a send's level against distance (0158 `Curve`): x is the distance as a fraction of
minDistance..maxDistance (clamped 0..1), y multiplies the send.
