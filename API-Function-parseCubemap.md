# Function: parseCubemap()

```ts
function parseCubemap(raw, path?): CubemapFaces;
```

Defined in: [src/engine/sky/cubemapFormat.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/cubemapFormat.ts#L22)

Read a cubemap asset; throws with a readable message when a face is missing.

## Parameters

### raw

`unknown`

### path?

`string` = `"cubemap"`

## Returns

[`CubemapFaces`](API-Type-CubemapFaces)
