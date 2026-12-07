# Type Alias: ShapeDesc3D

```ts
type ShapeDesc3D = 
  | {
  halfExtents: PhysicsVec3;
  kind: "box";
}
  | {
  kind: "sphere";
  radius: number;
}
  | {
  halfHeight: number;
  kind: "capsule";
  radius: number;
}
  | {
  convex: boolean;
  indices: Uint32Array;
  kind: "mesh";
  label?: string;
  vertices: Float32Array;
}
  | {
  columns: number;
  heights: Float32Array;
  kind: "heightfield";
  rows: number;
  sizeX: number;
  sizeZ: number;
};
```

Defined in: [src/plugins/physics/runtime/backend.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L63)

3D shapes, in the collider's frame.

## Union Members

### Type Literal

```ts
{
  halfExtents: PhysicsVec3;
  kind: "box";
}
```

***

### Type Literal

```ts
{
  kind: "sphere";
  radius: number;
}
```

***

### Type Literal

```ts
{
  halfHeight: number;
  kind: "capsule";
  radius: number;
}
```

Along y; `halfHeight` is the straight part's.

***

### Type Literal

```ts
{
  convex: boolean;
  indices: Uint32Array;
  kind: "mesh";
  label?: string;
  vertices: Float32Array;
}
```

Triangles (`indices` into `vertices`, xyz triples). `convex` wraps them in their hull, falling back to the triangles (with a warning) when flat.

***

### Type Literal

```ts
{
  columns: number;
  heights: Float32Array;
  kind: "heightfield";
  rows: number;
  sizeX: number;
  sizeZ: number;
}
```

A grid of heights (ADR 0689 §2) centred on the collider's origin, `sizeX` by `sizeZ`: sample (c, r) at
x = (c / (columns − 1) − ½) · sizeX, z = (r / (rows − 1) − ½) · sizeZ, height `heights[r · columns + c]`.
