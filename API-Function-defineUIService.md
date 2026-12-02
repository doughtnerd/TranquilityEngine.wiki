# Function: defineUIService()

```ts
function defineUIService(component, options): UIServiceDef;
```

Defined in: [src/plugins/ui/runtime/uiServices.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiServices.ts#L52)

Declare the service for views of `component` (a project path, `ui/Hud.svelte` or `asset:ui/Hud.svelte`; matched as
project paths are, without regard to case). One per file: declaring a file again throws, except while scripts reload.

## Parameters

### component

`string`

### options

[`UIServiceOptions`](API-Interface-UIServiceOptions)

## Returns

[`UIServiceDef`](API-Interface-UIServiceDef)
