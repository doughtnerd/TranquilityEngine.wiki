# Interface: CrowdHeroStats

Defined in: [src/plugins/crowds/runtime/heroes.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/heroes.ts#L50)

The pool's counters (`crowd.stats`, the Profiler's promotions a second). Written in place.

## Properties

### demotions

```ts
demotions: number;
```

Defined in: [src/plugins/crowds/runtime/heroes.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/heroes.ts#L54)

***

### inUse

```ts
inUse: number;
```

Defined in: [src/plugins/crowds/runtime/heroes.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/heroes.ts#L52)

Heroes standing for an agent now.

***

### promotions

```ts
promotions: number;
```

Defined in: [src/plugins/crowds/runtime/heroes.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/heroes.ts#L53)

***

### refusals

```ts
refusals: number;
```

Defined in: [src/plugins/crowds/runtime/heroes.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/heroes.ts#L56)

Promotions refused because every hero was in use (a frame an agent waited counts once).
