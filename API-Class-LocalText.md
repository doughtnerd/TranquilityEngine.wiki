# Class: LocalText

Defined in: [src/engine/localisation/Locale.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L223)

A key and arguments, resolved when read (Unreal's `FText`): `toString()` is `Locale.t(key, args)` in the current
language. `view.props.title = Locale.text("quest.title", { name })` shows the title and follows language changes.

## Constructors

### Constructor

```ts
new LocalText(key, args?): LocalText;
```

Defined in: [src/engine/localisation/Locale.ts:228](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L228)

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

Defined in: [src/engine/localisation/Locale.ts:225](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L225)

***

### key

```ts
readonly key: string;
```

Defined in: [src/engine/localisation/Locale.ts:224](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L224)

## Methods

### toString()

```ts
toString(): string;
```

Defined in: [src/engine/localisation/Locale.ts:239](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L239)

The message in the current language (cached until the language or the tables change).

#### Returns

`string`

***

### with()

```ts
with(args): LocalText;
```

Defined in: [src/engine/localisation/Locale.ts:234](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L234)

The same key with these arguments over its own.

#### Parameters

##### args

[`MessageArgs`](API-Type-MessageArgs)

#### Returns

`LocalText`
