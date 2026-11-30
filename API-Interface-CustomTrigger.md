# Interface: CustomTrigger

Defined in: [src/engine/input/triggers.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/triggers.ts#L212)

One mapping's instance of a custom trigger, made by its factory (each mapping gets its own, so
it may keep state in closures).

## Properties

### pulsed?

```ts
readonly pulsed?: boolean;
```

Defined in: [src/engine/input/triggers.ts:224](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/triggers.ts#L224)

Read after each `update`: true when it fired a pulse (each pulse performs the action again, as `pulse` does).

***

### reads?

```ts
readonly reads?: readonly string[];
```

Defined in: [src/engine/input/triggers.ts:216](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/triggers.ts#L216)

Actions it reads through `others` (bare names are of the mapping's set). They're resolved first, as a chord's are.

***

### type?

```ts
readonly type?: TriggerType;
```

Defined in: [src/engine/input/triggers.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/triggers.ts#L214)

Explicit (default), implicit or blocker; a spec's `type` overrides it.

## Methods

### update()

```ts
update(
   actuated, 
   dt, 
   others
): boolean | TriggerStateValue;
```

Defined in: [src/engine/input/triggers.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/triggers.ts#L222)

One frame: `actuated` is whether the mapping's value is actuated now, `dt` the frame's
seconds. Return a `TriggerState` (0 none, 1 ongoing, 2 triggered), or true / false for
triggered / none.

#### Parameters

##### actuated

`boolean`

##### dt

`number`

##### others

[`TriggerWorld`](API-Interface-TriggerWorld)

#### Returns

`boolean` \| [`TriggerStateValue`](API-Type-TriggerStateValue)
