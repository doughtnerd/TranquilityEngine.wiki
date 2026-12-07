# Interface: SkyAtmosphere

Defined in: [src/engine/sky/skyFormat.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L43)

## Properties

### groundColor

```ts
groundColor: string;
```

Defined in: [src/engine/sky/skyFormat.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L51)

The ground below the horizon.

***

### mie

```ts
mie: number;
```

Defined in: [src/engine/sky/skyFormat.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L47)

Haze (Mie) scattering, relative to a clear day's (1): more is whiter and hazier around the sun.

***

### mieAnisotropy

```ts
mieAnisotropy: number;
```

Defined in: [src/engine/sky/skyFormat.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L49)

How forward the haze scatters, 0–0.99 (0.76 = typical).

***

### rayleigh

```ts
rayleigh: number;
```

Defined in: [src/engine/sky/skyFormat.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L45)

Air (Rayleigh) scattering, relative to Earth's (1): more is bluer by day and redder at sunset.
