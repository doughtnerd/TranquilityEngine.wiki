# Interface: WaterSample

Defined in: [src/engine/render/water/WaterSurface.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L24)

## Properties

### breaking

```ts
breaking: number;
```

Defined in: [src/engine/render/water/WaterSurface.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L34)

0–1: how much the waves break there, where a baked depth map makes them shoal (ADR 0663); 0 in deep water.

***

### height

```ts
height: number;
```

Defined in: [src/engine/render/water/WaterSurface.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L26)

World-space height of the surface above (x, z).

***

### normal

```ts
normal: Vector3;
```

Defined in: [src/engine/render/water/WaterSurface.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L28)

World-space unit normal of the surface there.

***

### velocity

```ts
velocity: Vector3;
```

Defined in: [src/engine/render/water/WaterSurface.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L30)

World-space velocity of the water there (units per second): the waves' orbital motion (ADR 0663).

***

### waveHeight

```ts
waveHeight: number;
```

Defined in: [src/engine/render/water/WaterSurface.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L32)

Crest-to-trough height the waves reach there, in world units (twice their summed amplitudes, after shoaling).
