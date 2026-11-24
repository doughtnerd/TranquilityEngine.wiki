# Interface: DialogueMemory

Defined in: [src/plugins/audio/runtime/dialogue/memory.ts:10](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/dialogue/memory.ts#L10)

`Audio.dialogue.memory()`: plain JSON. Times are seconds since (so ≥ 0), relative to when it was taken.

## Properties

### events

```ts
events: Record<string, {
  history: string[];
  since: number | null;
}>;
```

Defined in: [src/plugins/audio/runtime/dialogue/memory.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/dialogue/memory.ts#L12)

Per event: seconds since it last spoke, and its last spoken line keys (newest last, at most 8).

***

### lines

```ts
lines: Record<string, number>;
```

Defined in: [src/plugins/audio/runtime/dialogue/memory.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/dialogue/memory.ts#L14)

Per line key: seconds since it was last said by an event.

***

### once

```ts
once: string[];
```

Defined in: [src/plugins/audio/runtime/dialogue/memory.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/dialogue/memory.ts#L16)

Line keys with `once` that were said (never again this session).
