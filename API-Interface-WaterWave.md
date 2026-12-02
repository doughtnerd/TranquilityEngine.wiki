# Interface: WaterWave

Defined in: [src/engine/render/water/gerstner.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/gerstner.ts#L25)

One wave of a water surface.

## Properties

### direction

```ts
direction: number;
```

Defined in: [src/engine/render/water/gerstner.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/gerstner.ts#L27)

Direction of travel in degrees around the up axis: 0 is +X, 90 is +Z.

***

### speed

```ts
speed: number;
```

Defined in: [src/engine/render/water/gerstner.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/gerstner.ts#L33)

Units per second; 0 uses the deep-water speed √(g·L/2π), and a negative speed runs the wave backward.

***

### steepness

```ts
steepness: number;
```

Defined in: [src/engine/render/water/gerstner.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/gerstner.ts#L31)

0 (flat) to 1 (sharp crests that just fold). The amplitude is `steepness × wavelength / 2π`.

***

### wavelength

```ts
wavelength: number;
```

Defined in: [src/engine/render/water/gerstner.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/gerstner.ts#L29)

Crest-to-crest distance in world units.
