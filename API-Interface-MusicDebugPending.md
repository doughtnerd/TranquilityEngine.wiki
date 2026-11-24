# Interface: MusicDebugPending

Defined in: [src/plugins/audio/runtime/debugTypes.ts:304](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L304)

`MusicDebugRow.pending` (§1.6): the change, when it lands, and the rule that supplied it.

## Properties

### enter

```ts
enter: string;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:319](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L319)

***

### exit

```ts
exit: string;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:318](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L318)

The rule's exit and enter points as written (`"nextBar"`, `"cue:outro"`, ...).

***

### parent

```ts
parent: string;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:316](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L316)

Id of the container that supplied the rule (the common parent).

***

### rule

```ts
rule: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:310](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L310)

Index of the matched rule in its container's list; -1 for the default rule.

***

### ruleKey

```ts
ruleKey: string;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:312](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L312)

`"from>to"` as the rule names them (`*` for a wildcard).

***

### tier

```ts
tier: 1 | 2 | 3 | 4;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:314](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L314)

Specificity tier 1..4 (§2.4).

***

### time

```ts
time: string;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:308](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L308)

Where it lands, `"bar:beat"` in the playing segment.

***

### to

```ts
to: string;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:306](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L306)

Target child id.
