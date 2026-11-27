# Interface: ActionEvent

Defined in: [src/engine/input/actions.ts:340](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L340)

One action phase change this frame (`ActionEvents`): a local player's, from the evaluator, or a
networked pawn's, derived from the tick's phase flags when a server writes a client's actions
onto it (ADR 0337).

## Properties

### action

```ts
readonly action: string;
```

Defined in: [src/engine/input/actions.ts:348](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L348)

***

### index

```ts
readonly index: number;
```

Defined in: [src/engine/input/actions.ts:346](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L346)

The local player's index (on a server, the index of the client's local player driving the pawn).

***

### node

```ts
readonly node: GameObject;
```

Defined in: [src/engine/input/actions.ts:344](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L344)

The node whose action set changed: the local player's node, or the server's pawn.

***

### phase

```ts
readonly phase: ActionEventPhase;
```

Defined in: [src/engine/input/actions.ts:349](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L349)

***

### player

```ts
readonly player: GameObject;
```

Defined in: [src/engine/input/actions.ts:342](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L342)

The local player's node; for a pawn a network server drives, the owning connection's node (`net.Connection`).

***

### set

```ts
readonly set: ActionSetDef;
```

Defined in: [src/engine/input/actions.ts:347](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L347)

***

### value

```ts
readonly value: number;
```

Defined in: [src/engine/input/actions.ts:351](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L351)

The action's value then (a vector's length; `x`, `y`, `z` hold its components).

***

### x

```ts
readonly x: number;
```

Defined in: [src/engine/input/actions.ts:352](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L352)

***

### y

```ts
readonly y: number;
```

Defined in: [src/engine/input/actions.ts:353](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L353)

***

### z

```ts
readonly z: number;
```

Defined in: [src/engine/input/actions.ts:354](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L354)
