# Interface: AssetSource

Defined in: [src/engine/scene/Assets.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Assets.ts#L18)

## Methods

### get()

```ts
get(path): unknown;
```

Defined in: [src/engine/scene/Assets.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Assets.ts#L21)

The asset value for `path` by its kind (ADR 0254): parsed JSON for `.json` files, the text of text files, a URL otherwise.

#### Parameters

##### path

`string`

#### Returns

`unknown`

***

### has()

```ts
has(path): boolean;
```

Defined in: [src/engine/scene/Assets.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Assets.ts#L19)

#### Parameters

##### path

`string`

#### Returns

`boolean`

***

### paths()?

```ts
paths?(): Iterable<string>;
```

Defined in: [src/engine/scene/Assets.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Assets.ts#L26)

Every path the source holds, when it can list them (ADR 0356: string tables are found by name). A source without
it still serves lookups; what it holds just isn't discovered.

#### Returns

`Iterable`\<`string`\>
