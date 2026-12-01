# Variable: Locale

```ts
const Locale: object;
```

Defined in: [src/engine/localisation/Locale.ts:254](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L254)

Localised text and formatting (ADR 0356 §6). `Locale.t("menu.start")` is the message in the current language, the key
itself (with one warning) when no language of its chain has it; `Locale.setLanguage("fr")` switches every text.

## Type Declaration

### direction

#### Get Signature

```ts
get direction(): "ltr" | "rtl";
```

The current language's text direction.

##### Returns

`"ltr"` \| `"rtl"`

### epoch

#### Get Signature

```ts
get epoch(): number;
```

Rises whenever resolved text can change: a language switch, a table edit in the editor, hot reload.

##### Returns

`number`

### language

#### Get Signature

```ts
get language(): string;
```

The current text language.

##### Returns

`string`

### languages

#### Get Signature

```ts
get languages(): readonly LocaleLanguage[];
```

The shipped languages, in `project.json`'s order.

##### Returns

readonly [`LocaleLanguage`](API-Interface-LocaleLanguage)[]

### pendingLanguage

#### Get Signature

```ts
get pendingLanguage(): string | null;
```

The language a switch in progress is loading, else null.

##### Returns

`string` \| `null`

### debug()

```ts
debug(): LocaleDebug;
```

The current and pending language and the keys that fell back or were missing lately (the profiler, tests).

#### Returns

`LocaleDebug`

### format()

```ts
format(message, args?): string;
```

An ICU message written at runtime (mod data, a server's text), formatted in the current language.

#### Parameters

##### message

`string`

##### args?

`Readonly`\<`Record`\<`string`, [`MessageArg`](API-Type-MessageArg)\>\>

#### Returns

`string`

### formatDate()

```ts
formatDate(value, options?): string;
```

#### Parameters

##### value

`number` \| `Date`

##### options?

`DateTimeFormatOptions`

#### Returns

`string`

### formatList()

```ts
formatList(items, options?): string;
```

#### Parameters

##### items

readonly `string`[]

##### options?

`ListFormatOptions`

#### Returns

`string`

### formatNumber()

```ts
formatNumber(value, options?): string;
```

#### Parameters

##### value

`number` \| `bigint`

##### options?

`NumberFormatOptions`

#### Returns

`string`

### formatRelativeTime()

```ts
formatRelativeTime(
   value, 
   unit, 
   options?
): string;
```

#### Parameters

##### value

`number`

##### unit

`RelativeTimeFormatUnit`

##### options?

`RelativeTimeFormatOptions`

#### Returns

`string`

### has()

```ts
has(key): boolean;
```

True when a language of the current chain has a message for `key`.

#### Parameters

##### key

`string`

#### Returns

`boolean`

### onChange()

```ts
onChange(fn): () => void;
```

Call `fn` after every language change; returns the unsubscribe function.

#### Parameters

##### fn

(`e`) => `void`

#### Returns

() => `void`

### setLanguage()

```ts
setLanguage(code): Promise<void>;
```

Switch to a shipped language: its strings and fonts load first, then `language`, `epoch` and the `onChange`
listeners change together, and the choice is remembered for the next start (when the project remembers it). An
unknown or unshipped code rejects with one warning and changes nothing; a later switch supersedes this one (which
then resolves without switching). Switching to the current language changes nothing and calls no listener (it still
supersedes a pending switch, and is remembered).

#### Parameters

##### code

`string`

#### Returns

`Promise`\<`void`\>

### t()

```ts
t(key, args?): string;
```

The message of `key` in the current language, with `args`; the key itself (warned once) when it is missing.

#### Parameters

##### key

`string`

##### args?

`Readonly`\<`Record`\<`string`, [`MessageArg`](API-Type-MessageArg)\>\>

#### Returns

`string`

### text()

```ts
text(key, args?): LocalText;
```

`key` and `args` as a `LocalText`, which resolves in whatever language is current when it is read.

#### Parameters

##### key

`string`

##### args?

`Readonly`\<`Record`\<`string`, [`MessageArg`](API-Type-MessageArg)\>\>

#### Returns

[`LocalText`](API-Class-LocalText)
