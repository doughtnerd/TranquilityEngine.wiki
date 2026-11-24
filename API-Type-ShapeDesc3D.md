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
};
```

Defined in: [src/plugins/physics/runtime/backend.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L56)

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
