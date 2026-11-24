# Type Alias: ShapeDesc2D

```ts
type ShapeDesc2D = 
  | {
  halfExtents: PhysicsVec2;
  kind: "box";
}
  | {
  kind: "circle";
  radius: number;
}
  | {
  halfHeight: number;
  kind: "capsule";
  radius: number;
}
  | {
  kind: "convexPolygons";
  label?: string;
  outline: readonly PhysicsPoint2[];
  parts: readonly (readonly PhysicsPoint2[])[];
}
  | {
  kind: "convexHull";
  points: readonly PhysicsPoint2[];
}
  | {
  kind: "polyline";
  oriented?: boolean;
  points: readonly PhysicsPoint2[];
}
  | {
  fixInternalEdges?: boolean;
  kind: "compound";
  parts: readonly object[];
};
```

Defined in: [src/plugins/physics/runtime/backend.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L41)

2D shapes, in the collider's frame.

## Union Members

### Type Literal

```ts
{
  halfExtents: PhysicsVec2;
  kind: "box";
}
```

***

### Type Literal

```ts
{
  kind: "circle";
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

Upright (along y); `halfHeight` is the straight part's.

***

### Type Literal

```ts
{
  kind: "convexPolygons";
  label?: string;
  outline: readonly PhysicsPoint2[];
  parts: readonly (readonly PhysicsPoint2[])[];
}
```

A polygon split into convex parts (one part: a convex hull). If a part has no hull, the closed `outline` collides as a line.

***

### Type Literal

```ts
{
  kind: "convexHull";
  points: readonly PhysicsPoint2[];
}
```

The convex hull of the points (a tiny circle when they have none).

***

### Type Literal

```ts
{
  kind: "polyline";
  oriented?: boolean;
  points: readonly PhysicsPoint2[];
}
```

A line through the points; closed shapes repeat the first point. Oriented lines are solid on their left only.

***

### Type Literal

```ts
{
  fixInternalEdges?: boolean;
  kind: "compound";
  parts: readonly object[];
}
```

Several shapes as one collider; `fixInternalEdges` keeps bodies sliding over the seams from catching.
