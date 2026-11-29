# Interface: NetworkTime

Defined in: [src/engine/core/networkTime.ts:6](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/networkTime.ts#L6)

Network time (ADR 0033): ticks and round-trip time on Worlds joined by a transport. Read it as
`Time.network`, `this.time.network` or `ctx.time.network`. Kept up to date by the World's network
session (`session.ts`), which explains how clients estimate the server's tick.

## Properties

### interpolationFraction

```ts
readonly interpolationFraction: number;
```

Defined in: [src/engine/core/networkTime.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/networkTime.ts#L14)

0..1 progress between `interpolationTick` and the next tick.

***

### interpolationTick

```ts
readonly interpolationTick: number;
```

Defined in: [src/engine/core/networkTime.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/networkTime.ts#L12)

Clients: the tick remote objects are drawn at, behind the latest snapshot by the interpolation buffer. Servers: `tick`.

***

### rtt

```ts
readonly rtt: number;
```

Defined in: [src/engine/core/networkTime.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/networkTime.ts#L16)

Clients: smoothed round-trip time in milliseconds. Servers: 0 (per-connection RTT is on each Connection).

***

### serverTick

```ts
readonly serverTick: number;
```

Defined in: [src/engine/core/networkTime.ts:10](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/networkTime.ts#L10)

Clients: the server tick being predicted (ahead of the server by about RTT/2 plus the command slack, so inputs arrive in time). Servers: `tick`.

***

### tick

```ts
readonly tick: number;
```

Defined in: [src/engine/core/networkTime.ts:8](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/networkTime.ts#L8)

This World's simulation tick: fixed steps since it started simulating the networked game.

***

### tickRate

```ts
readonly tickRate: number;
```

Defined in: [src/engine/core/networkTime.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/networkTime.ts#L18)

Fixed simulation ticks per second, shared by client and server.
