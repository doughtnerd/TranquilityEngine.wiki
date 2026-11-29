# Interface: RebindResult

Defined in: [src/engine/input/rebind.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L45)

## Properties

### action

```ts
readonly action: string;
```

Defined in: [src/engine/input/rebind.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L47)

***

### canceled

```ts
readonly canceled: boolean;
```

Defined in: [src/engine/input/rebind.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L50)

***

### chord

```ts
readonly chord: readonly string[];
```

Defined in: [src/engine/input/rebind.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L54)

A chord rebind's controls, modifiers first (`modifier0`…) then the main control, as bound. Empty for other rebinds.

***

### conflicts

```ts
readonly conflicts: readonly string[];
```

Defined in: [src/engine/input/rebind.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L56)

Other mappings now using the control, in any context the player could have active, as `"<context>: <action>"`.

***

### control

```ts
readonly control: string | null;
```

Defined in: [src/engine/input/rebind.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L49)

The new control path (a chord's main control); null when canceled.

***

### player

```ts
readonly player: GameObject;
```

Defined in: [src/engine/input/rebind.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L46)

***

### reason

```ts
readonly reason: RebindCancelReason | null;
```

Defined in: [src/engine/input/rebind.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L52)

Why it was canceled; null when it bound.
