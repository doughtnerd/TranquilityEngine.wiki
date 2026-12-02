# Interface: UIServiceOptions

Defined in: [src/plugins/ui/runtime/uiServices.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiServices.ts#L32)

## Extended by

- [`UIServiceDef`](API-Interface-UIServiceDef)

## Properties

### perPlayer?

```ts
readonly perPlayer?: boolean;
```

Defined in: [src/plugins/ui/runtime/uiServices.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiServices.ts#L36)

One instance per view player (split screen) instead of one per World.

***

### worlds?

```ts
readonly worlds?: readonly WorldTag[];
```

Defined in: [src/plugins/ui/runtime/uiServices.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiServices.ts#L34)

The Worlds it runs in, by tag, as a system's `worlds` (default: every World).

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
