# Interface: UIControlMapperSetting

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L96)

One accessibility row: a toggle (On/Off) or a stepper (− value +).

## Properties

### action

```ts
readonly action: string | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L99)

The action it's for (invert Y, sensitivity, hold-to-toggle), or null.

***

### decrease

```ts
readonly decrease: UIButton | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L108)

A stepper's buttons, or null for a toggle.

***

### enabled

```ts
readonly enabled: boolean;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L104)

False for the repeat steppers while repeat is off.

***

### increase

```ts
readonly increase: UIButton | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L109)

***

### label

```ts
readonly label: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L100)

***

### setting

```ts
readonly setting: UIControlMapperSettingKind;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L97)

***

### toggle

```ts
readonly toggle: UIButton | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L106)

A toggle's button, or null for a stepper. These buttons are focusable, like the cells.

***

### value

```ts
readonly value: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L102)

What it shows: the `on` or `off` text, or the stepper's value ("1.5×", "0.4 s", "15%").
