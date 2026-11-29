# Function: parseCubemap()

```ts
function parseCubemap(raw, path?): CubemapFaces;
```

Defined in: [src/engine/sky/cubemapFormat.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/cubemapFormat.ts#L27)

Read a cubemap asset; throws with a readable message when a face is missing or the file is
another format (a header-less file is read, ADR 0478).

## Parameters

### raw

`unknown`

### path?

`string` = `"cubemap"`

## Returns

[`CubemapFaces`](API-Type-CubemapFaces)
