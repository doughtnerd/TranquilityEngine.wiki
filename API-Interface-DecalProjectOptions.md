# Interface: DecalProjectOptions

Defined in: [src/plugins/decals/runtime/Decals.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L27)

A 3D decal to place (`Decals.project`).

## Properties

### angleFade?

```ts
readonly angleFade?: Vec2Input;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L45)

Radians: full strength below x, gone past y. Default π/3, π/2.

***

### blend?

```ts
readonly blend?: DecalBlend;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L39)

***

### color?

```ts
readonly color?: Color;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L37)

***

### edgeFade?

```ts
readonly edgeFade?: Vec3Input;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L47)

Soft, ragged edges (ADR 0775), as fractions of the box: x at each side, y from the bottom, z from the top. Default none.

***

### fadeOut?

```ts
readonly fadeOut?: number;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L51)

Seconds its fade-out takes. Default 0.5.

***

### lifetime?

```ts
readonly lifetime?: number;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L49)

Seconds of World time it lives before fading out. Default: until removed.

***

### material?

```ts
readonly material?: string;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L35)

A material asset or shader graph; default the built-in decal material showing `texture`.

***

### opacity?

```ts
readonly opacity?: number;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L38)

***

### order?

```ts
readonly order?: number;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L41)

Among overlapping decals, higher draws on top. Default 0.

***

### parent?

```ts
readonly parent?: GameObject | null;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L53)

A node it follows (a bullet hole in a swinging door): `position` and `rotation` are then in its space. Destroying the node removes the decal.

***

### position

```ts
readonly position: Vec3Input;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L29)

Where the box's centre is, in world space (or in `parent`'s space when it has one).

***

### rotation?

```ts
readonly rotation?: Quaternion | QuatLike;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L31)

How it's turned: it projects along its rotated +Z. Default: none (projecting along world +Z).

***

### size?

```ts
readonly size?: Vec3Input;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L33)

The box: width, height and projection depth. Default 1, 1, 1.

***

### texture?

```ts
readonly texture?: string;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L36)

***

### uvOffset?

```ts
readonly uvOffset?: Vec2Input;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L43)

***

### uvScale?

```ts
readonly uvScale?: Vec2Input;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L42)
