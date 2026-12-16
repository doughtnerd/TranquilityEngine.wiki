# Class: Water

Defined in: [src/engine/render/water/WaterSurface.ts:238](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L238)

Water queries for the current World (ADR 0072).

## Constructors

### Constructor

```ts
new Water(): Water;
```

#### Returns

`Water`

## Accessors

### surface

#### Get Signature

```ts
get static surface(): WaterSurface | null;
```

Defined in: [src/engine/render/water/WaterSurface.ts:240](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L240)

The World's first enabled WaterSurface, or null.

##### Returns

[`WaterSurface`](API-Class-WaterSurface) \| `null`

***

### time

#### Get Signature

```ts
get static time(): number;
```

Defined in: [src/engine/render/water/WaterSurface.ts:245](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L245)

The water clock of the current World, in seconds: what the waves are drawn and sampled at.

##### Returns

`number`

## Methods

### sample()

```ts
static sample(x, z): WaterSample | null;
```

Defined in: [src/engine/render/water/WaterSurface.ts:250](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L250)

The height and normal of the World's first enabled WaterSurface at world (x, z); null without one.

#### Parameters

##### x

`number`

##### z

`number`

#### Returns

[`WaterSample`](API-Interface-WaterSample) \| `null`
