# Interface: DecalStampOptions

Defined in: [src/plugins/decals/runtime/Decals.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L57)

A 2D decal to stamp (`Decals.stamp`).

## Properties

### clip?

```ts
readonly clip?: GameObject | null;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L71)

A node whose sprite clips the stamp (drawn only where it is opaque). Default: none. Destroying the node removes the decal.

***

### color?

```ts
readonly color?: Color;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L66)

***

### fadeOut?

```ts
readonly fadeOut?: number;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L73)

***

### lifetime?

```ts
readonly lifetime?: number;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L72)

***

### opacity?

```ts
readonly opacity?: number;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L67)

***

### orderInLayer?

```ts
readonly orderInLayer?: number;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L69)

***

### position

```ts
readonly position: 
  | Vec3Like
  | readonly [number, number, number]
  | readonly number[]
  | Vec2Like
  | readonly [number, number];
```

Defined in: [src/plugins/decals/runtime/Decals.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L59)

Where its pivot is, in world space (z 0 for a Vector2).

***

### rotation?

```ts
readonly rotation?: number;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L61)

Radians about Z. Default 0.

***

### size?

```ts
readonly size?: Vec2Input;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L63)

Its size; default the sprite's pixel size over pixels per unit.

***

### sortingLayer?

```ts
readonly sortingLayer?: string;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L68)

***

### sprite

```ts
readonly sprite: string;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L65)

The image (or a slice of it).
