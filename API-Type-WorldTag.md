# Type Alias: WorldTag

```ts
type WorldTag = "default" | "client" | "server" | "local" | "editor" | string & object;
```

Defined in: [src/engine/core/worlds.ts:11](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L11)

A World tag. The presets are below; projects can add their own (`"ai"`, `"replay"`).
