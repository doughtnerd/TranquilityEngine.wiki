# Variable: DEG2RAD

```ts
const DEG2RAD: number;
```

Defined in: [src/engine/core/math.ts:9](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L9)

Engine-owned math types (ADR 0010: three.js types never appear in the public API).

Vectors and quaternions can be plain values or *live views* over engine storage
(ADR 0019): a view reads and writes the backing array directly and notifies its owner
on change, so `transform.position.x += 1` moves the node.
