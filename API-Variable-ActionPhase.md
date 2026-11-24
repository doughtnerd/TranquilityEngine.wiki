# Variable: ActionPhase

```ts
const ActionPhase: object;
```

Defined in: [src/engine/input/actions.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L29)

Phase flags (`<action>$phase`).

## Type Declaration

### canceled

```ts
readonly canceled: 256 = 256;
```

It stopped while ongoing, without triggering.

### completed

```ts
readonly completed: 128 = 128;
```

It stopped being triggered.

### held

```ts
readonly held: 1 = 1;
```

Actuated: a button past the press point, an axis or vector not zero.

### ongoing

```ts
readonly ongoing: 16 = 16;
```

Its triggers are part-way (a hold not long enough yet, a combo half done).

### performed

```ts
readonly performed: 64 = 64;
```

It became triggered this frame (tick), or a pulse fired.

### pressed

```ts
readonly pressed: 2 = 2;
```

Became actuated this frame (tick).

### released

```ts
readonly released: 4 = 4;
```

Stopped being actuated this frame (tick).

### started

```ts
readonly started: 8 = 8;
```

Its triggers started (None → Ongoing or Triggered).

### triggered

```ts
readonly triggered: 32 = 32;
```

Its triggers are satisfied (level).
