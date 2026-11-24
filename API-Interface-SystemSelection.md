# Interface: SystemSelection

Defined in: [src/engine/core/worlds.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L23)

Systems to add to or leave out of a World by name, on top of those its tags select.

## Properties

### exclude?

```ts
exclude?: readonly string[];
```

Defined in: [src/engine/core/worlds.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L27)

Catalog systems left out even though their filter matches.

***

### include?

```ts
include?: readonly string[];
```

Defined in: [src/engine/core/worlds.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L25)

Catalog systems added even though their `worlds` filter doesn't match the World's tags.
