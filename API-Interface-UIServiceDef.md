# Interface: UIServiceDef

Defined in: [src/plugins/ui/runtime/uiServices.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiServices.ts#L41)

A registered service: what `defineUIService` returns.

## Extends

- [`UIServiceOptions`](API-Interface-UIServiceOptions)

## Properties

### component

```ts
readonly component: string;
```

Defined in: [src/plugins/ui/runtime/uiServices.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiServices.ts#L43)

The component file it serves, as written.

***

### perPlayer?

```ts
readonly perPlayer?: boolean;
```

Defined in: [src/plugins/ui/runtime/uiServices.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiServices.ts#L36)

One instance per view player (split screen) instead of one per World.

#### Inherited from

[`UIServiceOptions`](API-Interface-UIServiceOptions).[`perPlayer`](API-Interface-UIServiceOptions#perplayer)

***

### worlds?

```ts
readonly worlds?: readonly WorldTag[];
```

Defined in: [src/plugins/ui/runtime/uiServices.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiServices.ts#L34)

The Worlds it runs in, by tag, as a system's `worlds` (default: every World).

#### Inherited from

[`UIServiceOptions`](API-Interface-UIServiceOptions).[`worlds`](API-Interface-UIServiceOptions#worlds)

## Methods

### create()

```ts
create(context): UIServiceInstance;
```

Defined in: [src/plugins/ui/runtime/uiServices.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiServices.ts#L37)

#### Parameters

##### context

[`UIServiceContext`](API-Interface-UIServiceContext)

#### Returns

[`UIServiceInstance`](API-Interface-UIServiceInstance)

#### Inherited from

[`UIServiceOptions`](API-Interface-UIServiceOptions).[`create`](API-Interface-UIServiceOptions#create)
