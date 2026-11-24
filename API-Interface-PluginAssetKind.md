# Interface: PluginAssetKind

Defined in: [src/plugins/thirdParty.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/thirdParty.ts#L25)

The static part of an asset kind (ADR 0133): enough for the Assets browser to recognise and label files without running plugin code.

## Properties

### extensions

```ts
readonly extensions: readonly string[];
```

Defined in: [src/plugins/thirdParty.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/thirdParty.ts#L28)

Lower case, with the dot: [".spin.json"].

***

### icon

```ts
readonly icon: string;
```

Defined in: [src/plugins/thirdParty.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/thirdParty.ts#L31)

An SVG path (`d`) in a 24×24 box.

***

### id

```ts
readonly id: string;
```

Defined in: [src/plugins/thirdParty.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/thirdParty.ts#L26)

***

### label

```ts
readonly label: string;
```

Defined in: [src/plugins/thirdParty.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/thirdParty.ts#L29)
