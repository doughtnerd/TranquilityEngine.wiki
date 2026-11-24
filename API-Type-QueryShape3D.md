# Type Alias: QueryShape3D

```ts
type QueryShape3D = 
  | {
  kind: "sphere";
  radius: number;
}
  | {
  halfExtents: PhysicsVec3;
  kind: "box";
}
  | {
  halfHeight: number;
  kind: "capsule";
  radius: number;
};
```

Defined in: [src/plugins/physics/runtime/backend.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L68)
