# Interface: SkyAtmosphere

Defined in: [src/engine/sky/skyFormat.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L38)

## Properties

### groundColor

```ts
groundColor: string;
```

Defined in: [src/engine/sky/skyFormat.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L46)

The ground below the horizon.

***

### mie

```ts
mie: number;
```

Defined in: [src/engine/sky/skyFormat.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L42)

Haze (Mie) scattering, relative to a clear day's (1): more is whiter and hazier around the sun.

***

### mieAnisotropy

```ts
mieAnisotropy: number;
```

Defined in: [src/engine/sky/skyFormat.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L44)

How forward the haze scatters, 0–0.99 (0.76 = typical).

***

### rayleigh

```ts
rayleigh: number;
```

Defined in: [src/engine/sky/skyFormat.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L40)

Air (Rayleigh) scattering, relative to Earth's (1): more is bluer by day and redder at sunset.
