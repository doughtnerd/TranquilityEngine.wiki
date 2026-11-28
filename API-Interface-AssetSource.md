# Interface: AssetSource

Defined in: [src/engine/scene/Assets.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Assets.ts#L19)

## Methods

### get()

```ts
get(path): unknown;
```

Defined in: [src/engine/scene/Assets.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Assets.ts#L22)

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

Defined in: [src/engine/scene/Assets.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Assets.ts#L20)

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

Defined in: [src/engine/scene/Assets.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Assets.ts#L27)

Every path the source holds, when it can list them (ADR 0356: string tables are found by name). A source without
it still serves lookups; what it holds just isn't discovered.

#### Returns

`Iterable`\<`string`\>
