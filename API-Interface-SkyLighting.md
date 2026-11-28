# Interface: SkyLighting

Defined in: [src/engine/sky/skyFormat.ts:122](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L122)

## Properties

### bake

```ts
bake: boolean;
```

Defined in: [src/engine/sky/skyFormat.ts:130](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L130)

Bake the sky to a cubemap for image-based lighting and reflections.

***

### bakeSize

```ts
bakeSize: number;
```

Defined in: [src/engine/sky/skyFormat.ts:132](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L132)

Pixels per side of each cube face of the bake: 32–512.

***

### driveSunLight

```ts
driveSunLight: boolean;
```

Defined in: [src/engine/sky/skyFormat.ts:124](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L124)

Point the World's main directional light along the sun (the moon at night), with its colour.

***

### moonIntensity

```ts
moonIntensity: number;
```

Defined in: [src/engine/sky/skyFormat.ts:128](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L128)

The driven light's intensity under a full moon.

***

### rebakeHours

```ts
rebakeHours: number;
```

Defined in: [src/engine/sky/skyFormat.ts:134](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L134)

Rebake when the time of day has moved this many hours since the last bake.

***

### rebakeInterval

```ts
rebakeInterval: number;
```

Defined in: [src/engine/sky/skyFormat.ts:136](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L136)

At most one rebake per this many seconds while settings change.

***

### sunIntensity

```ts
sunIntensity: number;
```

Defined in: [src/engine/sky/skyFormat.ts:126](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L126)

The driven light's intensity at noon on a clear day.
