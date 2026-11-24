# Interface: InputStats

Defined in: [src/engine/net/messages.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L75)

A connection's input counters for one stream (server).

## Properties

### late

```ts
readonly late: number;
```

Defined in: [src/engine/net/messages.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L81)

Of those, ticks whose input arrived after all, too late to use.

***

### received

```ts
readonly received: number;
```

Defined in: [src/engine/net/messages.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L77)

Ticks simulated with their own input.

***

### repeated

```ts
readonly repeated: number;
```

Defined in: [src/engine/net/messages.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L79)

Ticks simulated with the newest earlier input because theirs hadn't arrived (a misprediction on the client).
