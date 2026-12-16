# Interface: WaterSample

Defined in: [src/engine/render/water/WaterSurface.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L21)

The water surface at a point, in world space.

## Properties

### breaking

```ts
breaking: number;
```

Defined in: [src/engine/render/water/WaterSurface.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L31)

0–1: how much the waves break there, where a baked depth map makes them shoal (ADR 0663); 0 in deep water.

***

### height

```ts
height: number;
```

Defined in: [src/engine/render/water/WaterSurface.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L23)

World-space height of the surface above (x, z).

***

### normal

```ts
normal: Vector3;
```

Defined in: [src/engine/render/water/WaterSurface.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L25)

World-space unit normal of the surface there.

***

### velocity

```ts
velocity: Vector3;
```

Defined in: [src/engine/render/water/WaterSurface.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L27)

World-space velocity of the water there (units per second): the waves' orbital motion (ADR 0663).

***

### waveHeight

```ts
waveHeight: number;
```

Defined in: [src/engine/render/water/WaterSurface.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L29)

Crest-to-trough height the waves reach there, in world units (twice their summed amplitudes, after shoaling).
