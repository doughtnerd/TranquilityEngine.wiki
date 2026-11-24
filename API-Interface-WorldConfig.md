# Interface: WorldConfig

Defined in: [src/engine/core/worlds.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L34)

One World, as a declarative bootstrap lists it in `project.json` or as `Engine.createWorld`
takes it at runtime.

## Properties

### input?

```ts
input?: boolean;
```

Defined in: [src/engine/core/worlds.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L49)

Whether the World receives local input. Default: the World with the main view does.

***

### lobby?

```ts
lobby?: LobbyOptions;
```

Defined in: [src/engine/core/worlds.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L54)

Turn on the lobby service in this server World (ADR 0068): see `LobbyOptions` and the multiplayer guide.

***

### name

```ts
name: string;
```

Defined in: [src/engine/core/worlds.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L36)

Unique within the Engine.

***

### renders?

```ts
renders?: boolean;
```

Defined in: [src/engine/core/worlds.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L47)

Whether the World wants to draw. Default: true unless it's tagged `server`. Of the Worlds that
want to, the first gets the Engine's main view (the editor tiles the others, ADR 0034).

***

### replication?

```ts
replication?: ReplicationSettings;
```

Defined in: [src/engine/core/worlds.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L56)

How this World sends snapshots when it's a network server (ADR 0101). Ignored otherwise.

***

### scenes?

```ts
scenes?: readonly string[];
```

Defined in: [src/engine/core/worlds.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L51)

Scenes loaded when the World starts, in order (the first replaces, the rest are additive).

***

### systems?

```ts
systems?: SystemSelection;
```

Defined in: [src/engine/core/worlds.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L52)

***

### tags?

```ts
tags?: readonly WorldTag[];
```

Defined in: [src/engine/core/worlds.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L38)

Default: `DEFAULT_WORLD_TAGS`.

***

### tickRate?

```ts
tickRate?: number;
```

Defined in: [src/engine/core/worlds.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L40)

Fixed steps per second. Default: `1 / project.time.fixedDeltaTime` (60).

***

### timeScale?

```ts
timeScale?: number;
```

Defined in: [src/engine/core/worlds.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L42)

Starting time scale. Default 1.
