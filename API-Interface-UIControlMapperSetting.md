# Interface: UIControlMapperSetting

Defined in: [src/engine/ui/controlMapper.ts:187](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L187)

One accessibility row: a toggle (On/Off) or a stepper (− value +).

## Properties

### action

```ts
readonly action: string | null;
```

Defined in: [src/engine/ui/controlMapper.ts:190](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L190)

The action it's for (invert Y, sensitivity, hold-to-toggle), or null.

***

### decrease

```ts
readonly decrease: UIButton | null;
```

Defined in: [src/engine/ui/controlMapper.ts:199](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L199)

A stepper's buttons, or null for a toggle.

***

### enabled

```ts
readonly enabled: boolean;
```

Defined in: [src/engine/ui/controlMapper.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L195)

False for the repeat steppers while repeat is off.

***

### increase

```ts
readonly increase: UIButton | null;
```

Defined in: [src/engine/ui/controlMapper.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L200)

***

### label

```ts
readonly label: string;
```

Defined in: [src/engine/ui/controlMapper.ts:191](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L191)

***

### setting

```ts
readonly setting: UIControlMapperSettingKind;
```

Defined in: [src/engine/ui/controlMapper.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L188)

***

### toggle

```ts
readonly toggle: UIButton | null;
```

Defined in: [src/engine/ui/controlMapper.ts:197](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L197)

A toggle's button, or null for a stepper. These buttons are focusable, like the cells.

***

### value

```ts
readonly value: string;
```

Defined in: [src/engine/ui/controlMapper.ts:193](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L193)

What it shows: the `on` or `off` text, or the stepper's value ("1.5×", "0.4 s", "15%").
