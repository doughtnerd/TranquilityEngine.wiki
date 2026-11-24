# Class: LocalText

Defined in: [src/engine/localisation/Locale.ts:221](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L221)

A key and arguments, resolved when read (Unreal's `FText`): `toString()` is `Locale.t(key, args)` in the current
language. `ui.data.title = Locale.text("quest.title", { name })` shows the title and follows language changes.

## Constructors

### Constructor

```ts
new LocalText(key, args?): LocalText;
```

Defined in: [src/engine/localisation/Locale.ts:226](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L226)

#### Parameters

##### key

`string`

##### args?

  \| `Readonly`\<`Record`\<`string`, [`MessageArg`](API-Type-MessageArg)\>\>
  \| `null` = `null`

#### Returns

`LocalText`

## Properties

### args

```ts
readonly args: 
  | Readonly<Record<string, MessageArg>>
  | null;
```

Defined in: [src/engine/localisation/Locale.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L223)

***

### key

```ts
readonly key: string;
```

Defined in: [src/engine/localisation/Locale.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L222)

## Methods

### toString()

```ts
toString(): string;
```

Defined in: [src/engine/localisation/Locale.ts:237](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L237)

The message in the current language (cached until the language or the tables change).

#### Returns

`string`

***

### with()

```ts
with(args): LocalText;
```

Defined in: [src/engine/localisation/Locale.ts:232](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L232)

The same key with these arguments over its own.

#### Parameters

##### args

[`MessageArgs`](API-Type-MessageArgs)

#### Returns

`LocalText`
