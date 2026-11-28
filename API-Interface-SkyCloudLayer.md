# Interface: SkyCloudLayer

Defined in: [src/engine/sky/skyFormat.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L84)

## Properties

### altitude

```ts
altitude: number;
```

Defined in: [src/engine/sky/skyFormat.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L97)

Height of the layer in km: lower layers curve down to the horizon faster.

***

### color

```ts
color: string;
```

Defined in: [src/engine/sky/skyFormat.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L98)

***

### coverage

```ts
coverage: number;
```

Defined in: [src/engine/sky/skyFormat.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L87)

How much of the sky is covered, 0–1.

***

### density

```ts
density: number;
```

Defined in: [src/engine/sky/skyFormat.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L89)

How thick and opaque the clouds are, 0–1.

***

### direction

```ts
direction: number;
```

Defined in: [src/engine/sky/skyFormat.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L95)

Degrees clockwise from north the wind blows towards.

***

### enabled

```ts
enabled: boolean;
```

Defined in: [src/engine/sky/skyFormat.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L85)

***

### scale

```ts
scale: number;
```

Defined in: [src/engine/sky/skyFormat.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L91)

Size of the cloud shapes (larger = bigger clouds).

***

### speed

```ts
speed: number;
```

Defined in: [src/engine/sky/skyFormat.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L93)

Drift speed (cloud widths per minute, roughly).
