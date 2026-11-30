# Class: Ray

Defined in: [src/engine/core/geometry.ts:5](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/geometry.ts#L5)

A half-line: `origin` plus `direction` (always normalized) times a distance (ADR 0073).

## Constructors

### Constructor

```ts
new Ray(origin?, direction?): Ray;
```

Defined in: [src/engine/core/geometry.ts:9](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/geometry.ts#L9)

#### Parameters

##### origin?

[`Vec3Input`](API-Type-Vec3Input) = `...`

##### direction?

[`Vec3Input`](API-Type-Vec3Input) = `...`

#### Returns

`Ray`

## Properties

### direction

```ts
readonly direction: Vector3;
```

Defined in: [src/engine/core/geometry.ts:7](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/geometry.ts#L7)

***

### origin

```ts
readonly origin: Vector3;
```

Defined in: [src/engine/core/geometry.ts:6](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/geometry.ts#L6)

## Methods

### at()

```ts
at(t): Vector3;
```

Defined in: [src/engine/core/geometry.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/geometry.ts#L15)

The point `t` units along the ray.

#### Parameters

##### t

`number`

#### Returns

[`Vector3`](API-Class-Vector3)

***

### toString()

```ts
toString(): string;
```

Defined in: [src/engine/core/geometry.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/geometry.ts#L23)

#### Returns

`string`
