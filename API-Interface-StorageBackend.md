# Interface: StorageBackend

Defined in: [src/engine/platform/Storage.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/Storage.ts#L14)

## Properties

### root?

```ts
readonly root?: string;
```

Defined in: [src/engine/platform/Storage.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/Storage.ts#L20)

The folder the backend writes files under, where it writes files (desktop); undefined otherwise.

## Methods

### delete()

```ts
delete(namespace, key): Promise<void>;
```

Defined in: [src/engine/platform/Storage.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/Storage.ts#L17)

#### Parameters

##### namespace

`StorageNamespace`

##### key

`string`

#### Returns

`Promise`\<`void`\>

***

### list()

```ts
list(namespace): Promise<string[]>;
```

Defined in: [src/engine/platform/Storage.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/Storage.ts#L18)

#### Parameters

##### namespace

`StorageNamespace`

#### Returns

`Promise`\<`string`[]\>

***

### load()

```ts
load(namespace, key): Promise<unknown>;
```

Defined in: [src/engine/platform/Storage.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/Storage.ts#L16)

#### Parameters

##### namespace

`StorageNamespace`

##### key

`string`

#### Returns

`Promise`\<`unknown`\>

***

### save()

```ts
save(
   namespace, 
   key, 
   value
): Promise<void>;
```

Defined in: [src/engine/platform/Storage.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/Storage.ts#L15)

#### Parameters

##### namespace

`StorageNamespace`

##### key

`string`

##### value

`unknown`

#### Returns

`Promise`\<`void`\>
