# Interface: UIControlMapperSetting

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L95)

One accessibility row: a toggle (On/Off) or a stepper (− value +).

## Properties

### action

```ts
readonly action: string | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L98)

The action it's for (invert Y, sensitivity, hold-to-toggle), or null.

***

### decrease

```ts
readonly decrease: UIButton | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L107)

A stepper's buttons, or null for a toggle.

***

### enabled

```ts
readonly enabled: boolean;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L103)

False for the repeat steppers while repeat is off.

***

### increase

```ts
readonly increase: UIButton | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L108)

***

### label

```ts
readonly label: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L99)

***

### setting

```ts
readonly setting: UIControlMapperSettingKind;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L96)

***

### toggle

```ts
readonly toggle: UIButton | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L105)

A toggle's button, or null for a stepper. These buttons are focusable, like the cells.

***

### value

```ts
readonly value: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L101)

What it shows: the `on` or `off` text, or the stepper's value ("1.5×", "0.4 s", "15%").
