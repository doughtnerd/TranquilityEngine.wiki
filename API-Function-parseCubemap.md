# Function: parseCubemap()

```ts
function parseCubemap(raw, path?): CubemapFaces;
```

Defined in: [src/engine/sky/cubemapFormat.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/cubemapFormat.ts#L21)

Read a cubemap asset; throws with a readable message when a face is missing.

## Parameters

### raw

`unknown`

### path?

`string` = `"cubemap"`

## Returns

[`CubemapFaces`](API-Type-CubemapFaces)
