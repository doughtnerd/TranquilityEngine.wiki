# Function: tHtml()

```ts
function tHtml(key, args?): string;
```

Defined in: [src/engine/localisation/t.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/t.ts#L36)

ADR 0429: the message of `key` as inline HTML, for `{@html tHtml("hud.coins", { count })}` in a Svelte component. A
message may carry the inline subset (`You have <b>{count}</b> coins`; translators keep the tags), which then draws as
styled runs. Each string argument is escaped, so text from a player (a name) shows as typed and can never add markup;
numbers and dates format as in `t`, and a `LocalText` argument is another message, kept as written. Follows language
changes as `t` does.

## Parameters

### key

`string`

### args?

`Readonly`\<`Record`\<`string`, [`MessageArg`](API-Type-MessageArg)\>\>

## Returns

`string`
