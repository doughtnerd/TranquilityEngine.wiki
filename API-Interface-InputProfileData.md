# Interface: InputProfileData

Defined in: [src/engine/input/profiles.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L46)

What `input.<profile>.json` holds (format 2; format 1 files are upgraded on load).

## Properties

### accessibility

```ts
accessibility: InputAccessibility;
```

Defined in: [src/engine/input/profiles.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L54)

***

### additions

```ts
additions: Record<string, MappingSpec[]>;
```

Defined in: [src/engine/input/profiles.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L51)

Mappings the player added, by context, in the context assets' mapping shape.

***

### format

```ts
format: 2;
```

Defined in: [src/engine/input/profiles.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L47)

***

### overrides

```ts
overrides: Record<string, string>;
```

Defined in: [src/engine/input/profiles.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L49)

Control replacements: `"<context>/<mapping index>/<action>/<part>"` → control path. Parts: control, up, down, left, right, negative, positive, modifier0…

***

### removals

```ts
removals: Record<string, InputProfileRemoval[]>;
```

Defined in: [src/engine/input/profiles.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L53)

Mappings the player removed from a context's own mappings, by context.
