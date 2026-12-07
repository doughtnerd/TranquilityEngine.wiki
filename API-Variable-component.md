# Variable: component

```ts
const component: (id, options?) => <T>(value, _context) => void = behavior;
```

Defined in: [src/engine/core/registry.ts:299](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/registry.ts#L299)

Class decorator for built-in engine components. Same as `@behavior`.

Class decorator: register a GameBehavior under a stable id used by scene files.

## Parameters

### id

`string`

### options?

[`ComponentOptions`](API-Interface-ComponentOptions)

## Returns

\<`T`\>(`value`, `_context`) => `void`
