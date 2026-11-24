# Type Alias: RibbonTextureMode

```ts
type RibbonTextureMode = "stretch" | "tile" | "distributePerSegment" | "repeatPerSegment";
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L21)

How the texture runs along the ribbon: once over its length (`stretch`), repeating every `textureScale.x` world
units (`tile`), once over its points by index (`distributePerSegment`), or once per segment (`repeatPerSegment`).
