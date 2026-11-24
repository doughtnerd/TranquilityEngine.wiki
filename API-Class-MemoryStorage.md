# Class: MemoryStorage

Defined in: [src/engine/platform/Storage.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/Storage.ts#L24)

Storage in memory (tests, headless Engines): the same value contract as every built-in backend (ADR 0317).

## Extends

- `EncodedStorage`

## Constructors

### Constructor

```ts
new MemoryStorage(): MemoryStorage;
```

Defined in: [src/engine/platform/Storage.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/Storage.ts#L25)

#### Returns

`MemoryStorage`

#### Overrides

`EncodedStorage.constructor`

## Accessors

### root

#### Get Signature

```ts
get root(): string | undefined;
```

Defined in: [src/engine/platform/storageScope.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/storageScope.ts#L83)

The folder this storage writes its files under, where it writes files (Tauri: the scope's folder).

##### Returns

`string` \| `undefined`

#### Inherited from

`EncodedStorage.root`

## Methods

### delete()

```ts
delete(ns, key): Promise<void>;
```

Defined in: [src/engine/platform/storageScope.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/storageScope.ts#L96)

#### Parameters

##### ns

`StorageNamespace`

##### key

`string`

#### Returns

`Promise`\<`void`\>

#### Inherited from

`EncodedStorage.delete`

***

### list()

```ts
list(ns): Promise<string[]>;
```

Defined in: [src/engine/platform/storageScope.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/storageScope.ts#L100)

#### Parameters

##### ns

`StorageNamespace`

#### Returns

`Promise`\<`string`[]\>

#### Inherited from

`EncodedStorage.list`

***

### load()

```ts
load(ns, key): Promise<unknown>;
```

Defined in: [src/engine/platform/storageScope.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/storageScope.ts#L91)

#### Parameters

##### ns

`StorageNamespace`

##### key

`string`

#### Returns

`Promise`\<`unknown`\>

#### Inherited from

`EncodedStorage.load`

***

### save()

```ts
save(
   ns, 
   key, 
   value
): Promise<void>;
```

Defined in: [src/engine/platform/storageScope.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/platform/storageScope.ts#L87)

#### Parameters

##### ns

`StorageNamespace`

##### key

`string`

##### value

`unknown`

#### Returns

`Promise`\<`void`\>

#### Inherited from

`EncodedStorage.save`
