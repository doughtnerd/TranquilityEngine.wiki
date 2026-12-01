# Variable: InputPlayers

```ts
const InputPlayers: object;
```

Defined in: [src/engine/input/facade.ts:347](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L347)

Local players (ADR 0337): who has joined, joining and leaving by hand (`input.join: "manual"`).

## Type Declaration

### all()

```ts
all(): PlayerInput[];
```

Every player in the current World, by index.

#### Returns

[`PlayerInput`](API-Class-PlayerInput)[]

### get()

```ts
get(index): PlayerInput | null;
```

Player `index` in the current World, or null if they haven't joined.

#### Parameters

##### index

`number`

#### Returns

[`PlayerInput`](API-Class-PlayerInput) \| `null`

### join()

```ts
join(index?): PlayerInput;
```

Join a player (the lowest free index unless given). Pair devices with `player.pair(device)`.

#### Parameters

##### index?

`number`

#### Returns

[`PlayerInput`](API-Class-PlayerInput)

### leave()

```ts
leave(index): void;
```

Remove a player: their devices are unpaired and `PlayerLeft` announces it.

#### Parameters

##### index

`number`

#### Returns

`void`

### of()

```ts
of(node): PlayerInput;
```

The input of the player controlling `node` (its pawn's), as `this.input` gives a behavior on it.

#### Parameters

##### node

[`GameObject`](API-Class-GameObject)

#### Returns

[`PlayerInput`](API-Class-PlayerInput)
