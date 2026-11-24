# Class: Storage

Defined in: [src/engine/platform/Storage.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/Storage.ts#L37)

## Constructors

### Constructor

```ts
new Storage(): Storage;
```

#### Returns

`Storage`

## Methods

### delete()

```ts
static delete(key, namespace?): Promise<void>;
```

Defined in: [src/engine/platform/Storage.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/Storage.ts#L58)

#### Parameters

##### key

`string`

##### namespace?

`StorageNamespace` = `"saves"`

#### Returns

`Promise`\<`void`\>

***

### list()

```ts
static list(namespace?): Promise<string[]>;
```

Defined in: [src/engine/platform/Storage.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/Storage.ts#L62)

#### Parameters

##### namespace?

`StorageNamespace` = `"saves"`

#### Returns

`Promise`\<`string`[]\>

***

### load()

```ts
static load<T>(key, namespace?): Promise<T | undefined>;
```

Defined in: [src/engine/platform/Storage.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/Storage.ts#L54)

#### Type Parameters

##### T

`T` = `unknown`

#### Parameters

##### key

`string`

##### namespace?

`StorageNamespace` = `"saves"`

#### Returns

`Promise`\<`T` \| `undefined`\>

***

### save()

```ts
static save(
   key, 
   value, 
   namespace?
): Promise<void>;
```

Defined in: [src/engine/platform/Storage.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/Storage.ts#L50)

#### Parameters

##### key

`string`

##### value

`unknown`

##### namespace?

`StorageNamespace` = `"saves"`

#### Returns

`Promise`\<`void`\>
