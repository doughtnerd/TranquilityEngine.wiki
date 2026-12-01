# Interface: LoadProgress

Defined in: [src/engine/core/loadProgress.ts:10](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/loadProgress.ts#L10)

How far a load has come.

## Properties

### done

```ts
readonly done: number;
```

Defined in: [src/engine/core/loadProgress.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/loadProgress.ts#L16)

Units done in this phase (files, pipelines, captures).

***

### phase

```ts
readonly phase: LoadPhase;
```

Defined in: [src/engine/core/loadProgress.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/loadProgress.ts#L14)

The phase in progress.

***

### progress

```ts
readonly progress: number;
```

Defined in: [src/engine/core/loadProgress.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/loadProgress.ts#L12)

0..1 over the whole load, its phases weighted.

***

### total

```ts
readonly total: number;
```

Defined in: [src/engine/core/loadProgress.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/loadProgress.ts#L18)

Units in this phase.
