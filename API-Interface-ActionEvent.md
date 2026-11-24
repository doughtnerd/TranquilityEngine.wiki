# Interface: ActionEvent

Defined in: [src/engine/input/actions.ts:300](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L300)

One action phase change this frame (`ActionEvents`): a local player's, from the evaluator, or a
networked pawn's, derived from the tick's phase flags when a server writes a client's actions
onto it (ADR 0337).

## Properties

### action

```ts
readonly action: string;
```

Defined in: [src/engine/input/actions.ts:308](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L308)

***

### index

```ts
readonly index: number;
```

Defined in: [src/engine/input/actions.ts:306](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L306)

The local player's index (on a server, the index of the client's local player driving the pawn).

***

### node

```ts
readonly node: GameObject;
```

Defined in: [src/engine/input/actions.ts:304](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L304)

The node whose action set changed: the local player's node, or the server's pawn.

***

### phase

```ts
readonly phase: ActionEventPhase;
```

Defined in: [src/engine/input/actions.ts:309](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L309)

***

### player

```ts
readonly player: GameObject;
```

Defined in: [src/engine/input/actions.ts:302](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L302)

The local player's node; for a pawn a network server drives, the owning connection's node (`net.Connection`).

***

### set

```ts
readonly set: ActionSetDef;
```

Defined in: [src/engine/input/actions.ts:307](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L307)

***

### value

```ts
readonly value: number;
```

Defined in: [src/engine/input/actions.ts:311](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L311)

The action's value then (a vector's length; `x`, `y`, `z` hold its components).

***

### x

```ts
readonly x: number;
```

Defined in: [src/engine/input/actions.ts:312](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L312)

***

### y

```ts
readonly y: number;
```

Defined in: [src/engine/input/actions.ts:313](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L313)

***

### z

```ts
readonly z: number;
```

Defined in: [src/engine/input/actions.ts:314](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L314)
