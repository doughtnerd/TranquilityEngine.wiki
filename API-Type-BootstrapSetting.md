# Type Alias: BootstrapSetting

```ts
type BootstrapSetting = BootstrapConfig | string;
```

Defined in: [src/engine/core/worlds.ts:123](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L123)

`project.json`'s `bootstrap`: a declarative config, or the path of a project script exporting
`bootstrap(engine)`. Omitted means the default bootstrap.
