# Function: defineTrigger()

```ts
function defineTrigger<P>(name, factory): void;
```

Defined in: [src/engine/input/triggers.ts:242](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/triggers.ts#L242)

Register a trigger kind that contexts (`*.input.json`, `defineInputContext`) and inline
mappings can name: `{ "action": "jump", "control": "…", "triggers": [{ "game.doubleHold": { "min": 0.3 } }] }`.
The name is namespaced, as ids are (`"game.doubleHold"`), so it never clashes with a built-in
trigger. Registering a name again replaces it, and bindings using it recompile.

```ts
defineTrigger<{ min: number }>("game.doubleHold", ({ min }) => {
  let held = 0;
  return { update: (actuated, dt) => ((held = actuated ? held + dt : 0) >= min ? 2 : actuated ? 1 : 0) };
});
```

## Type Parameters

### P

`P` = `unknown`

## Parameters

### name

`string`

### factory

[`TriggerFactory`](API-Type-TriggerFactory)\<`P`\>

## Returns

`void`
