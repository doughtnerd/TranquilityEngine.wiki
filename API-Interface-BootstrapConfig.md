# Interface: BootstrapConfig

Defined in: [src/engine/core/worlds.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L94)

The declarative bootstrap: `project.json`'s `bootstrap` section when it's an object.

## Properties

### links?

```ts
links?: readonly LinkConfig[];
```

Defined in: [src/engine/core/worlds.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L101)

Client-to-server links. Each applies once both of its Worlds exist: at start-up, or when game
code creates a Spawnable World it names (ADR 0062).

***

### templates?

```ts
templates?: Readonly<Record<string, Omit<WorldConfig, "name"> & object>>;
```

Defined in: [src/engine/core/worlds.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L103)

Spawnable Worlds: named World configs to create later: `Engine.createWorld("Match")` or `createWorld({ ...templates.Match, name })`.

***

### worlds

```ts
worlds: readonly WorldConfig[];
```

Defined in: [src/engine/core/worlds.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L96)

Worlds created at start, in order. The first is the Engine's default World (`engine.world`).
