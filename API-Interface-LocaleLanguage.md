# Interface: LocaleLanguage

Defined in: [src/engine/localisation/Locale.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L34)

A shipped language, as `Locale.languages` lists it.

## Properties

### code

```ts
readonly code: string;
```

Defined in: [src/engine/localisation/Locale.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L35)

***

### direction

```ts
readonly direction: "ltr" | "rtl";
```

Defined in: [src/engine/localisation/Locale.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L40)

***

### fallback

```ts
readonly fallback: readonly string[];
```

Defined in: [src/engine/localisation/Locale.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L39)

The languages its keys fall back to, in order (its own list, then the project's).

***

### name

```ts
readonly name: string;
```

Defined in: [src/engine/localisation/Locale.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/localisation/Locale.ts#L37)

Its name in itself (`Français`), for a language menu.
