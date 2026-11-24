# Interface: SkyCloudLayer

Defined in: [src/engine/sky/skyFormat.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L81)

## Properties

### altitude

```ts
altitude: number;
```

Defined in: [src/engine/sky/skyFormat.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L94)

Height of the layer in km: lower layers curve down to the horizon faster.

***

### color

```ts
color: string;
```

Defined in: [src/engine/sky/skyFormat.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L95)

***

### coverage

```ts
coverage: number;
```

Defined in: [src/engine/sky/skyFormat.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L84)

How much of the sky is covered, 0–1.

***

### density

```ts
density: number;
```

Defined in: [src/engine/sky/skyFormat.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L86)

How thick and opaque the clouds are, 0–1.

***

### direction

```ts
direction: number;
```

Defined in: [src/engine/sky/skyFormat.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L92)

Degrees clockwise from north the wind blows towards.

***

### enabled

```ts
enabled: boolean;
```

Defined in: [src/engine/sky/skyFormat.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L82)

***

### scale

```ts
scale: number;
```

Defined in: [src/engine/sky/skyFormat.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L88)

Size of the cloud shapes (larger = bigger clouds).

***

### speed

```ts
speed: number;
```

Defined in: [src/engine/sky/skyFormat.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L90)

Drift speed (cloud widths per minute, roughly).
