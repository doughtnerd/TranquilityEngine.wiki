# Interface: NavDebugSettings

Defined in: [src/plugins/navigation/runtime/navigationSystems.ts:127](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/navigationSystems.ts#L127)

What `Navigation.debug` asks the debug drawing to show (state only: the debug drawing reads it, through
`navigationOf(world).debug`). The same keys as the debug drawing's `NavDebugFlags`. All off by default.

## Properties

### costs

```ts
costs: boolean;
```

Defined in: [src/plugins/navigation/runtime/navigationSystems.ts:141](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/navigationSystems.ts#L141)

Polygons tinted by their runtime cost multiplier (NavCostVolume, ADR 0070).

***

### landing

```ts
landing: boolean;
```

Defined in: [src/plugins/navigation/runtime/navigationSystems.ts:135](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/navigationSystems.ts#L135)

Landing links.

***

### links

```ts
links: boolean;
```

Defined in: [src/plugins/navigation/runtime/navigationSystems.ts:131](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/navigationSystems.ts#L131)

Fold and jump links.

***

### navmesh

```ts
navmesh: boolean;
```

Defined in: [src/plugins/navigation/runtime/navigationSystems.ts:129](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/navigationSystems.ts#L129)

Polygon outlines, shared edges and chunk-face edges.

***

### paths

```ts
paths: boolean;
```

Defined in: [src/plugins/navigation/runtime/navigationSystems.ts:139](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/navigationSystems.ts#L139)

Agents' current paths.

***

### seams

```ts
seams: boolean;
```

Defined in: [src/plugins/navigation/runtime/navigationSystems.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/navigationSystems.ts#L137)

Seams between loaded chunks.

***

### volume

```ts
volume: boolean;
```

Defined in: [src/plugins/navigation/runtime/navigationSystems.ts:133](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/navigationSystems.ts#L133)

Flight volume leaves.
