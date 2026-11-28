# Interface: SkyCloudLayer

Defined in: [src/engine/sky/skyFormat.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L83)

## Properties

### altitude

```ts
altitude: number;
```

Defined in: [src/engine/sky/skyFormat.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L96)

Height of the layer in km: lower layers curve down to the horizon faster.

***

### color

```ts
color: string;
```

Defined in: [src/engine/sky/skyFormat.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L97)

***

### coverage

```ts
coverage: number;
```

Defined in: [src/engine/sky/skyFormat.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L86)

How much of the sky is covered, 0–1.

***

### density

```ts
density: number;
```

Defined in: [src/engine/sky/skyFormat.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L88)

How thick and opaque the clouds are, 0–1.

***

### direction

```ts
direction: number;
```

Defined in: [src/engine/sky/skyFormat.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L94)

Degrees clockwise from north the wind blows towards.

***

### enabled

```ts
enabled: boolean;
```

Defined in: [src/engine/sky/skyFormat.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L84)

***

### scale

```ts
scale: number;
```

Defined in: [src/engine/sky/skyFormat.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L90)

Size of the cloud shapes (larger = bigger clouds).

***

### speed

```ts
speed: number;
```

Defined in: [src/engine/sky/skyFormat.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L92)

Drift speed (cloud widths per minute, roughly).
