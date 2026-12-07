# Interface: SkyLighting

Defined in: [src/engine/sky/skyFormat.ts:141](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L141)

## Properties

### bake

```ts
bake: boolean;
```

Defined in: [src/engine/sky/skyFormat.ts:149](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L149)

Bake the sky to a cubemap for image-based lighting and reflections.

***

### bakeSize

```ts
bakeSize: number;
```

Defined in: [src/engine/sky/skyFormat.ts:151](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L151)

Pixels per side of each cube face of the bake: 32–512.

***

### driveSunLight

```ts
driveSunLight: boolean;
```

Defined in: [src/engine/sky/skyFormat.ts:143](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L143)

Point the World's main directional light along the sun (the moon at night), with its colour.

***

### moonIntensity

```ts
moonIntensity: number;
```

Defined in: [src/engine/sky/skyFormat.ts:147](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L147)

The driven light's intensity under a full moon.

***

### rebakeHours

```ts
rebakeHours: number;
```

Defined in: [src/engine/sky/skyFormat.ts:153](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L153)

Rebake when the time of day has moved this many hours since the last bake.

***

### rebakeInterval

```ts
rebakeInterval: number;
```

Defined in: [src/engine/sky/skyFormat.ts:155](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L155)

At most one rebake per this many seconds while settings change.

***

### sunIntensity

```ts
sunIntensity: number;
```

Defined in: [src/engine/sky/skyFormat.ts:145](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L145)

The driven light's intensity at noon on a clear day.
