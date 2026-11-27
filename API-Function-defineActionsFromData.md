# Function: defineActionsFromData()

```ts
function defineActionsFromData(spec): ActionSetDef;
```

Defined in: [src/engine/input/actionAssets.ts:113](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actionAssets.ts#L113)

Register the action set a `*.actions.json` file describes (ADR 0433), as `defineActions` does a code one.
Throws with every problem `actionSetProblems` finds. Defining an id again replaces the set.

## Parameters

### spec

[`ActionSetFile`](API-Interface-ActionSetFile)

## Returns

[`ActionSetDef`](API-Interface-ActionSetDef)
