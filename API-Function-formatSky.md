# Function: formatSky()

```ts
function formatSky(settings): string;
```

Defined in: [src/engine/sky/skyFormat.ts:322](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L322)

The file text for a sky asset: stable key order, two-space indent, trailing newline. `physicalUnits` is written only when on (ADR 0686), so existing skies save as before.

## Parameters

### settings

[`SkySettings`](API-Interface-SkySettings)

## Returns

`string`
