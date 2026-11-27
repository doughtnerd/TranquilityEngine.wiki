# Function: t()

```ts
function t(key, args?): string;
```

Defined in: [src/engine/localisation/t.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/t.ts#L22)

The message of `key` in the current language, with `args` (as `Locale.t`); in a UI component, it follows language changes.

## Parameters

### key

`string`

### args?

`Readonly`\<`Record`\<`string`, [`MessageArg`](API-Type-MessageArg)\>\>

## Returns

`string`
