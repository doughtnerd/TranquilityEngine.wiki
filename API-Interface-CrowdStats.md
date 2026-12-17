# Interface: CrowdStats

Defined in: [src/plugins/crowds/runtime/api.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/api.ts#L39)

A crowd's counters (`crowd.stats`), written in place each step.

## Properties

### agents

```ts
agents: number;
```

Defined in: [src/plugins/crowds/runtime/api.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/api.ts#L41)

Live agents, promoted included.

***

### byTier

```ts
readonly byTier: Uint32Array;
```

Defined in: [src/plugins/crowds/runtime/api.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/api.ts#L45)

Agents by tier 0–4, then past the draw range (index 5).

***

### heroes

```ts
readonly heroes: Readonly<CrowdHeroStats>;
```

Defined in: [src/plugins/crowds/runtime/api.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/api.ts#L48)

***

### simMs

```ts
simMs: number;
```

Defined in: [src/plugins/crowds/runtime/api.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/api.ts#L47)

Simulation time of the last step, milliseconds.

***

### target

```ts
target: number;
```

Defined in: [src/plugins/crowds/runtime/api.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/api.ts#L43)

The population the lanes in range ask for.
