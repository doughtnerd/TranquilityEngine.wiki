# Function: system()

```ts
function system(id, options?): <T>(value, context) => void;
```

Defined in: [src/engine/core/systemDecorators.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L63)

Class decorator: register a system under a stable id (ADR 0679), as `@behavior` does for components. The engine makes
one instance per World it runs in. Decorator order doesn't matter: registration waits until every decorator on the
class has run.

```ts
@system("game.Steering")
@updateInGroup(SimulationSystemGroup)
export class SteeringSystem implements ISystem {
  private ships!: Query;
  onCreate(state: SystemState) { this.ships = state.query(Transform, Ship); }
  onUpdate(state: SystemState) { for (const ship of this.ships) { … } }
}
```

## Parameters

### id

`string`

### options?

[`SystemOptions`](API-Interface-SystemOptions) = `{}`

## Returns

\<`T`\>(`value`, `context`) => `void`
