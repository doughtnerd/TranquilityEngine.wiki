# Interface: ActionReader\<Name\>

Defined in: [src/engine/input/actions.ts:128](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L128)

Reading an action set's row by action name.

## Type Parameters

### Name

`Name` *extends* `string` = `string`

## Methods

### canceled()

```ts
canceled(action): boolean;
```

Defined in: [src/engine/input/actions.ts:146](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L146)

#### Parameters

##### action

`Name`

#### Returns

`boolean`

***

### completed()

```ts
completed(action): boolean;
```

Defined in: [src/engine/input/actions.ts:145](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L145)

#### Parameters

##### action

`Name`

#### Returns

`boolean`

***

### elapsed()

```ts
elapsed(action): number;
```

Defined in: [src/engine/input/actions.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L137)

Seconds the action has been actuated (hold progress, charge).

#### Parameters

##### action

`Name`

#### Returns

`number`

***

### held()

```ts
held(action): boolean;
```

Defined in: [src/engine/input/actions.ts:138](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L138)

#### Parameters

##### action

`Name`

#### Returns

`boolean`

***

### ongoing()

```ts
ongoing(action): boolean;
```

Defined in: [src/engine/input/actions.ts:142](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L142)

#### Parameters

##### action

`Name`

#### Returns

`boolean`

***

### performed()

```ts
performed(action): boolean;
```

Defined in: [src/engine/input/actions.ts:144](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L144)

#### Parameters

##### action

`Name`

#### Returns

`boolean`

***

### phase()

```ts
phase(action): number;
```

Defined in: [src/engine/input/actions.ts:135](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L135)

The phase flags (`ActionPhase` bits).

#### Parameters

##### action

`Name`

#### Returns

`number`

***

### pressed()

```ts
pressed(action): boolean;
```

Defined in: [src/engine/input/actions.ts:139](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L139)

#### Parameters

##### action

`Name`

#### Returns

`boolean`

***

### released()

```ts
released(action): boolean;
```

Defined in: [src/engine/input/actions.ts:140](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L140)

#### Parameters

##### action

`Name`

#### Returns

`boolean`

***

### started()

```ts
started(action): boolean;
```

Defined in: [src/engine/input/actions.ts:141](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L141)

#### Parameters

##### action

`Name`

#### Returns

`boolean`

***

### triggered()

```ts
triggered(action): boolean;
```

Defined in: [src/engine/input/actions.ts:143](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L143)

#### Parameters

##### action

`Name`

#### Returns

`boolean`

***

### value()

```ts
value(action): number;
```

Defined in: [src/engine/input/actions.ts:130](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L130)

A button's or axis's value; a vector's length.

#### Parameters

##### action

`Name`

#### Returns

`number`

***

### vector2()

```ts
vector2(action, out?): Vector2;
```

Defined in: [src/engine/input/actions.ts:132](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L132)

A `vec2` action's value (+Y up). `out` is filled and returned when given.

#### Parameters

##### action

`Name`

##### out?

[`Vector2`](API-Class-Vector2)

#### Returns

[`Vector2`](API-Class-Vector2)

***

### vector3()

```ts
vector3(action, out?): Vector3;
```

Defined in: [src/engine/input/actions.ts:133](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L133)

#### Parameters

##### action

`Name`

##### out?

[`Vector3`](API-Class-Vector3)

#### Returns

[`Vector3`](API-Class-Vector3)
