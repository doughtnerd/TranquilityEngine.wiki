# Interface: SkySettings

Defined in: [src/engine/sky/skyFormat.ts:158](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L158)

## Properties

### atmosphere

```ts
atmosphere: SkyAtmosphere;
```

Defined in: [src/engine/sky/skyFormat.ts:161](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L161)

***

### clouds

```ts
clouds: SkyCloudLayer[];
```

Defined in: [src/engine/sky/skyFormat.ts:165](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L165)

***

### exposure

```ts
exposure: number;
```

Defined in: [src/engine/sky/skyFormat.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L169)

Exposure in stops (0 = unchanged, +1 = twice as bright).

***

### gradient

```ts
gradient: SkyGradient;
```

Defined in: [src/engine/sky/skyFormat.ts:162](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L162)

***

### horizon

```ts
horizon: SkyHorizon;
```

Defined in: [src/engine/sky/skyFormat.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L167)

***

### lighting

```ts
lighting: SkyLighting;
```

Defined in: [src/engine/sky/skyFormat.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L176)

***

### mode

```ts
mode: SkyMode;
```

Defined in: [src/engine/sky/skyFormat.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L159)

***

### moon

```ts
moon: SkyMoon;
```

Defined in: [src/engine/sky/skyFormat.ts:164](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L164)

***

### physicalUnits

```ts
physicalUnits: boolean;
```

Defined in: [src/engine/sky/skyFormat.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L175)

ADR 0686: physical units. On, the sky's radiance (sun disc, moon, sky, clouds) is in nits and the light it drives in
lux, `SKY_PHYSICAL_SCALE` times the unitless values (the default noon sun, `sunIntensity` 3, is a 100,000 lux sun),
to pair with Lights in physical units and a physical or automatic exposure. Off (the default): unitless.

***

### stars

```ts
stars: SkyStars;
```

Defined in: [src/engine/sky/skyFormat.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L166)

***

### sun

```ts
sun: SkySun;
```

Defined in: [src/engine/sky/skyFormat.ts:160](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L160)

***

### sunDisc

```ts
sunDisc: SkySunDisc;
```

Defined in: [src/engine/sky/skyFormat.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L163)
