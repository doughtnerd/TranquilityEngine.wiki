# Interface: SkyCloudLayer

Defined in: [src/engine/sky/skyFormat.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L92)

## Properties

### altitude

```ts
altitude: number;
```

Defined in: [src/engine/sky/skyFormat.ts:110](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L110)

Height of the layer in km: lower layers curve down to the horizon faster. Flat layers only.

***

### bottom

```ts
bottom: number;
```

Defined in: [src/engine/sky/skyFormat.ts:112](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L112)

Volumetric layers: the shell's base, metres above the ground.

***

### cloudType

```ts
cloudType: number;
```

Defined in: [src/engine/sky/skyFormat.ts:116](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L116)

Volumetric layers: the cloud shape over the shell's height, 0 (stratus, flat sheets) to 1 (cumulus, towers).

***

### color

```ts
color: string;
```

Defined in: [src/engine/sky/skyFormat.ts:117](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L117)

***

### coverage

```ts
coverage: number;
```

Defined in: [src/engine/sky/skyFormat.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L100)

How much of the sky is covered, 0–1.

***

### density

```ts
density: number;
```

Defined in: [src/engine/sky/skyFormat.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L102)

How thick and opaque the clouds are, 0–1.

***

### direction

```ts
direction: number;
```

Defined in: [src/engine/sky/skyFormat.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L108)

Degrees clockwise from north the wind blows towards.

***

### enabled

```ts
enabled: boolean;
```

Defined in: [src/engine/sky/skyFormat.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L93)

***

### scale

```ts
scale: number;
```

Defined in: [src/engine/sky/skyFormat.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L104)

Size of the cloud shapes (larger = bigger clouds).

***

### speed

```ts
speed: number;
```

Defined in: [src/engine/sky/skyFormat.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L106)

Drift speed (flat: cloud widths per minute, roughly; volumetric: tens of metres per second).

***

### top

```ts
top: number;
```

Defined in: [src/engine/sky/skyFormat.ts:114](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L114)

Volumetric layers: the shell's top, metres above the ground (at least `MIN_CLOUD_THICKNESS` above `bottom`).

***

### type

```ts
type: CloudLayerType;
```

Defined in: [src/engine/sky/skyFormat.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L98)

`flat` (noise on the sky dome at `altitude`) or `volumetric` (a shell between `bottom` and `top`, ray-marched,
ADR 0689). A volumetric layer draws flat when the quality tier's `volumetricClouds` is `off`.
