# Interface: SkyLighting

Defined in: [src/engine/sky/skyFormat.ts:119](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L119)

## Properties

### bake

```ts
bake: boolean;
```

Defined in: [src/engine/sky/skyFormat.ts:127](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L127)

Bake the sky to a cubemap for image-based lighting and reflections.

***

### bakeSize

```ts
bakeSize: number;
```

Defined in: [src/engine/sky/skyFormat.ts:129](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L129)

Pixels per side of each cube face of the bake: 32–512.

***

### driveSunLight

```ts
driveSunLight: boolean;
```

Defined in: [src/engine/sky/skyFormat.ts:121](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L121)

Point the World's main directional light along the sun (the moon at night), with its colour.

***

### moonIntensity

```ts
moonIntensity: number;
```

Defined in: [src/engine/sky/skyFormat.ts:125](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L125)

The driven light's intensity under a full moon.

***

### rebakeHours

```ts
rebakeHours: number;
```

Defined in: [src/engine/sky/skyFormat.ts:131](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L131)

Rebake when the time of day has moved this many hours since the last bake.

***

### rebakeInterval

```ts
rebakeInterval: number;
```

Defined in: [src/engine/sky/skyFormat.ts:133](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L133)

At most one rebake per this many seconds while settings change.

***

### sunIntensity

```ts
sunIntensity: number;
```

Defined in: [src/engine/sky/skyFormat.ts:123](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L123)

The driven light's intensity at noon on a clear day.
