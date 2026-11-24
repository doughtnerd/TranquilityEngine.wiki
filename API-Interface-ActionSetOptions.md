# Interface: ActionSetOptions

Defined in: [src/engine/input/actions.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L163)

## Properties

### encoding?

```ts
readonly encoding?: Partial<Record<string, {
  quantize?: number;
}>>;
```

Defined in: [src/engine/input/actions.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L170)

Networked sets: per-action wire encoding, e.g. `{ move: { quantize: 1 / 127 } }` (applied at the source).

***

### key?

```ts
readonly key?: string;
```

Defined in: [src/engine/input/actions.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L174)

The property name in system rows; default the id's last part, camel-cased (`game.PlayerActions` → `playerActions`).

***

### networked?

```ts
readonly networked?: boolean;
```

Defined in: [src/engine/input/actions.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L168)

Networked (ADR 0337): the set is also an input stream (`defineInput`) with the same id and
fields, so a server reads each client's actions in the same component on its pawn.

***

### redundancy?

```ts
readonly redundancy?: number;
```

Defined in: [src/engine/input/actions.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L172)

Networked sets: past ticks resent with each packet (`defineInput`'s `redundancy`).
