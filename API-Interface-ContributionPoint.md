# Interface: ContributionPoint\<T\>

Defined in: [src/plugins/runtimeContext.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/runtimeContext.ts#L35)

A contribution point another plugin owns (ADR 0133, 0137), such as the Physics plugin's backends: the
owner exports it from its public module, and plugins that depend on the owner contribute through
their context, so deactivating them removes what they added.

## Type Parameters

### T

`T`

## Properties

### id

```ts
readonly id: string;
```

Defined in: [src/plugins/runtimeContext.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/runtimeContext.ts#L37)

Unique, e.g. `myco.physics.backend`.

## Methods

### register()

```ts
register(value): () => void;
```

Defined in: [src/plugins/runtimeContext.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/runtimeContext.ts#L39)

Adds `value`; returns the undo.

#### Parameters

##### value

`T`

#### Returns

() => `void`
