# Interface: SkySun

Defined in: [src/engine/sky/skyFormat.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L21)

## Properties

### azimuth

```ts
azimuth: number;
```

Defined in: [src/engine/sky/skyFormat.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L35)

`manual` placement: degrees clockwise from north, seen from above.

***

### dayOfYear

```ts
dayOfYear: number;
```

Defined in: [src/engine/sky/skyFormat.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L29)

Day of the year, 1–365 (172 ≈ the June solstice). Sets the sun's height through the year and the moon's phase.

***

### elevation

```ts
elevation: number;
```

Defined in: [src/engine/sky/skyFormat.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L33)

`manual` placement: degrees above the horizon, -90–90.

***

### latitude

```ts
latitude: number;
```

Defined in: [src/engine/sky/skyFormat.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L27)

Degrees north (positive) or south of the equator, -90–90.

***

### northOffset

```ts
northOffset: number;
```

Defined in: [src/engine/sky/skyFormat.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L31)

Rotates the compass: degrees from the World's +Z axis to north, clockwise seen from above.

***

### placement

```ts
placement: SunPlacement;
```

Defined in: [src/engine/sky/skyFormat.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L23)

`timeOfDay` places the sun from the clock, latitude and date; `manual` from elevation and azimuth.

***

### timeOfDay

```ts
timeOfDay: number;
```

Defined in: [src/engine/sky/skyFormat.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L25)

Local solar time in hours, 0–24 (12 = noon).
