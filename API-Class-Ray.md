# Class: Ray

Defined in: [src/engine/core/math.ts:228](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L228)

A half-line: `origin` plus `direction` (always normalized) times a distance (ADR 0073).

## Constructors

### Constructor

```ts
new Ray(origin?, direction?): Ray;
```

Defined in: [src/engine/core/math.ts:232](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L232)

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

Defined in: [src/engine/core/math.ts:230](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L230)

***

### origin

```ts
readonly origin: Vector3;
```

Defined in: [src/engine/core/math.ts:229](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L229)

## Methods

### at()

```ts
at(t): Vector3;
```

Defined in: [src/engine/core/math.ts:238](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L238)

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

Defined in: [src/engine/core/math.ts:246](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L246)

#### Returns

`string`
