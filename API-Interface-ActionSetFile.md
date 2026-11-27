# Interface: ActionSetFile

Defined in: [src/engine/input/actionAssets.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actionAssets.ts#L27)

A `*.actions.json` file (ADR 0433).

## Properties

### actions

```ts
readonly actions: readonly ActionSetFileAction[];
```

Defined in: [src/engine/input/actionAssets.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actionAssets.ts#L29)

***

### encoding?

```ts
readonly encoding?: Readonly<Record<string, {
  quantize?: number;
}>>;
```

Defined in: [src/engine/input/actionAssets.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actionAssets.ts#L34)

***

### id

```ts
readonly id: string;
```

Defined in: [src/engine/input/actionAssets.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actionAssets.ts#L28)

***

### key?

```ts
readonly key?: string;
```

Defined in: [src/engine/input/actionAssets.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actionAssets.ts#L31)

The property name in system rows; default the id's last part, camel-cased.

***

### networked?

```ts
readonly networked?: boolean;
```

Defined in: [src/engine/input/actionAssets.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actionAssets.ts#L32)

***

### redundancy?

```ts
readonly redundancy?: number;
```

Defined in: [src/engine/input/actionAssets.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actionAssets.ts#L33)
