# Variable: Interest

```ts
const Interest: object;
```

Defined in: [src/engine/net/interest.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/interest.ts#L40)

Interest management on a server World (ADR 0121): connections' groups and viewpoints.

## Type Declaration

### groups()

```ts
groups(connection): readonly string[];
```

The groups a connection is in.

#### Parameters

##### connection

[`GameObject`](API-Class-GameObject)

#### Returns

readonly `string`[]

### inGroup()

```ts
inGroup(connection, group): boolean;
```

Whether a connection is in a group.

#### Parameters

##### connection

[`GameObject`](API-Class-GameObject)

##### group

`string`

#### Returns

`boolean`

### isRelevant()

```ts
isRelevant(connection, node): boolean;
```

Whether the ghost `node` is currently sent to `connection` (as of the last snapshot).

#### Parameters

##### connection

[`GameObject`](API-Class-GameObject)

##### node

[`GameObject`](API-Class-GameObject)

#### Returns

`boolean`

### join()

```ts
join(connection, group): void;
```

Put a connection in an interest group: ghosts whose `Replicated.group` is `group` become relevant to it.

#### Parameters

##### connection

[`GameObject`](API-Class-GameObject)

##### group

`string`

#### Returns

`void`

### leave()

```ts
leave(connection, group): void;
```

Take a connection out of an interest group.

#### Parameters

##### connection

[`GameObject`](API-Class-GameObject)

##### group

`string`

#### Returns

`void`

### setViewer()

```ts
setViewer(connection, viewer): void;
```

The node a connection's `relevantDistance` is measured from (a camera rig, a spectated
player), or null for the default: the root ghosts the connection owns (`Replicated.ownerId`).

#### Parameters

##### connection

[`GameObject`](API-Class-GameObject)

##### viewer

[`GameObject`](API-Class-GameObject) \| `null`

#### Returns

`void`

### viewer()

```ts
viewer(connection): GameObject | null;
```

The node set with `setViewer`, or null.

#### Parameters

##### connection

[`GameObject`](API-Class-GameObject)

#### Returns

[`GameObject`](API-Class-GameObject) \| `null`
