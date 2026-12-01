# Interface: SystemSelection

Defined in: [src/engine/core/worlds.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L26)

Systems to add to or leave out of a World by name, on top of those its tags select.

## Properties

### exclude?

```ts
exclude?: readonly string[];
```

Defined in: [src/engine/core/worlds.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L30)

Catalog systems left out even though their filter matches.

***

### include?

```ts
include?: readonly string[];
```

Defined in: [src/engine/core/worlds.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L28)

Catalog systems added even though their `worlds` filter doesn't match the World's tags.
