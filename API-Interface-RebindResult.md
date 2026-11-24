# Interface: RebindResult

Defined in: [src/engine/input/rebind.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L42)

## Properties

### action

```ts
readonly action: string;
```

Defined in: [src/engine/input/rebind.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L44)

***

### canceled

```ts
readonly canceled: boolean;
```

Defined in: [src/engine/input/rebind.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L47)

***

### chord

```ts
readonly chord: readonly string[];
```

Defined in: [src/engine/input/rebind.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L51)

A chord rebind's controls, modifiers first (`modifier0`…) then the main control, as bound. Empty for other rebinds.

***

### conflicts

```ts
readonly conflicts: readonly string[];
```

Defined in: [src/engine/input/rebind.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L53)

Other mappings now using the control, in any context the player could have active, as `"<context>: <action>"`.

***

### control

```ts
readonly control: string | null;
```

Defined in: [src/engine/input/rebind.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L46)

The new control path (a chord's main control); null when canceled.

***

### player

```ts
readonly player: GameObject;
```

Defined in: [src/engine/input/rebind.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L43)

***

### reason

```ts
readonly reason: RebindCancelReason | null;
```

Defined in: [src/engine/input/rebind.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L49)

Why it was canceled; null when it bound.
