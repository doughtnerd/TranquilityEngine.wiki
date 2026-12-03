# Interface: ReplicatedSettings

Defined in: [src/engine/net/replication.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/replication.ts#L24)

The settings of the `net.Replicated` component (its declared fields).

## Properties

### group

```ts
group: string;
```

Defined in: [src/engine/net/replication.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/replication.ts#L42)

Interest management (ADR 0121): relevant only to connections in this group (`Interest.join`); "": no group.

***

### importance

```ts
importance: number;
```

Defined in: [src/engine/net/replication.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/replication.ts#L33)

Relative send priority when a snapshot is full (1 = normal).

***

### mode

```ts
mode: ReplicationMode;
```

Defined in: [src/engine/net/replication.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/replication.ts#L26)

Default `"interpolated"`.

***

### ownerId

```ts
ownerId: number;
```

Defined in: [src/engine/net/replication.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/replication.ts#L31)

The owning connection's id (`Connection.id`; 0: the server owns it). Owners can send inputs for
it. (Not `owner`: that's every component's owning node.)

***

### relevantDistance

```ts
relevantDistance: number;
```

Defined in: [src/engine/net/replication.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/replication.ts#L40)

Interest management (ADR 0121): relevant only within this distance of a connection's viewpoint; 0: everywhere.

***

### replicateTransform

```ts
replicateTransform: boolean;
```

Defined in: [src/engine/net/replication.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/replication.ts#L38)

Replicate the node's local position, rotation and scale. Default true. (Not `transform`: that's
every component's Transform getter.)
