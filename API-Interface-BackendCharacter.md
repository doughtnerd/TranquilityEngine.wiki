# Interface: BackendCharacter\<D\>

Defined in: [src/plugins/physics/runtime/backend.ts:239](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L239)

A backend's character controller (capability `characterController`): computes how a collider can move, sliding along what it hits.

## Type Parameters

### D

`D` *extends* [`DimensionTypes`](API-Interface-DimensionTypes)

## Methods

### configure()

```ts
configure(settings): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:240](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L240)

#### Parameters

##### settings

[`CharacterSettings`](API-Interface-CharacterSettings)

#### Returns

`void`

***

### move()

```ts
move(
   collider, 
   motion, 
   groups
): object;
```

Defined in: [src/plugins/physics/runtime/backend.ts:242](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L242)

How far `collider` can move along `motion` (not moving it), ignoring sensors. Pushes dynamic bodies when configured to.

#### Parameters

##### collider

[`BackendCollider`](API-Interface-BackendCollider)\<`D`\>

##### motion

`D`\[`"vec"`\]

##### groups

`number`

#### Returns

`object`

##### grounded

```ts
grounded: boolean;
```

##### hits

```ts
hits: CharacterHit<D>[];
```

##### movement

```ts
movement: D["vec"];
```
