# Interface: UIServiceInstance

Defined in: [src/plugins/ui/runtime/uiServices.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiServices.ts#L23)

A World's instance of a service.

## Properties

### model?

```ts
readonly model?: unknown;
```

Defined in: [src/plugins/ui/runtime/uiServices.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiServices.ts#L25)

What views of the file get as their `model` prop (stores, ADR 0667).

## Methods

### dispose()?

```ts
dispose?(): void;
```

Defined in: [src/plugins/ui/runtime/uiServices.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiServices.ts#L29)

When its World goes, or scripts reload.

#### Returns

`void`

***

### update()?

```ts
update?(): void;
```

Defined in: [src/plugins/ui/runtime/uiServices.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiServices.ts#L27)

Once a frame, in `lateUpdate` before the UI host flushes.

#### Returns

`void`
