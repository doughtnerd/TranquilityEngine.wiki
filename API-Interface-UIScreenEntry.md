# Interface: UIScreenEntry

Defined in: [src/plugins/ui/runtime/uiScreens.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L31)

A screen in the stack.

## Properties

### name

```ts
readonly name: string;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L32)

***

### params

```ts
readonly params: Readonly<Record<string, string>>;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L35)

***

### path

```ts
readonly path: string;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L34)

Its address: the view's `path` pattern filled with `params` (`/results/42`).
