# Type Alias: QueryShape2D

```ts
type QueryShape2D = 
  | {
  kind: "circle";
  radius: number;
}
  | {
  halfExtents: PhysicsVec2;
  kind: "box";
}
  | {
  halfHeight: number;
  kind: "capsule";
  radius: number;
};
```

Defined in: [src/plugins/physics/runtime/backend.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L73)

Shapes for casts and overlap queries.
