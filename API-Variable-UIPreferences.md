# Variable: UIPreferences

```ts
const UIPreferences: object;
```

Defined in: [src/engine/ui/preferences.ts:110](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/preferences.ts#L110)

The player's UI preferences (ADR 0431): reduced motion and colour scheme, as CSS `@media` and Svelte read them.

## Type Declaration

### colorScheme

#### Get Signature

```ts
get colorScheme(): UIColorScheme;
```

The colour scheme the player prefers: their choice, else the system's. Set `null` to follow the system again.

##### Returns

[`UIColorScheme`](API-Type-UIColorScheme)

#### Set Signature

```ts
set colorScheme(value): void;
```

##### Parameters

###### value

[`UIColorScheme`](API-Type-UIColorScheme) \| `null`

##### Returns

`void`

### reducedMotion

#### Get Signature

```ts
get reducedMotion(): boolean;
```

Whether the player prefers reduced motion: their choice, else the system's. Set `null` to follow the system again.

##### Returns

`boolean`

#### Set Signature

```ts
set reducedMotion(value): void;
```

##### Parameters

###### value

`boolean` \| `null`

##### Returns

`void`

### onChange()

```ts
onChange(fn): () => void;
```

Call `fn` after every change (the player's or the system's); returns the unsubscribe.

#### Parameters

##### fn

() => `void`

#### Returns

() => `void`

### reset()

```ts
reset(): void;
```

Follow the system's preferences again; the saved values are deleted.

#### Returns

`void`
