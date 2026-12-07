# Interface: SkySun

Defined in: [src/engine/sky/skyFormat.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L26)

## Properties

### azimuth

```ts
azimuth: number;
```

Defined in: [src/engine/sky/skyFormat.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L40)

`manual` placement: degrees clockwise from north, seen from above.

***

### dayOfYear

```ts
dayOfYear: number;
```

Defined in: [src/engine/sky/skyFormat.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L34)

Day of the year, 1–365 (172 ≈ the June solstice). Sets the sun's height through the year and the moon's phase.

***

### elevation

```ts
elevation: number;
```

Defined in: [src/engine/sky/skyFormat.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L38)

`manual` placement: degrees above the horizon, -90–90.

***

### latitude

```ts
latitude: number;
```

Defined in: [src/engine/sky/skyFormat.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L32)

Degrees north (positive) or south of the equator, -90–90.

***

### northOffset

```ts
northOffset: number;
```

Defined in: [src/engine/sky/skyFormat.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L36)

Rotates the compass: degrees from the World's +Z axis to north, clockwise seen from above.

***

### placement

```ts
placement: SunPlacement;
```

Defined in: [src/engine/sky/skyFormat.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L28)

`timeOfDay` places the sun from the clock, latitude and date; `manual` from elevation and azimuth.

***

### timeOfDay

```ts
timeOfDay: number;
```

Defined in: [src/engine/sky/skyFormat.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L30)

Local solar time in hours, 0–24 (12 = noon).
