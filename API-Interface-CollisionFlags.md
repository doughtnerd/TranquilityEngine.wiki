# Interface: CollisionFlags

Defined in: [src/engine/physics/types.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/physics/types.ts#L70)

Which sides of a CharacterController touched something during its last `move` (ADR 0091).

## Properties

### above

```ts
readonly above: boolean;
```

Defined in: [src/engine/physics/types.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/physics/types.ts#L76)

Touched a ceiling.

***

### below

```ts
readonly below: boolean;
```

Defined in: [src/engine/physics/types.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/physics/types.ts#L72)

Touched ground it can stand on (or is snapped to it).

***

### sides

```ts
readonly sides: boolean;
```

Defined in: [src/engine/physics/types.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/physics/types.ts#L74)

Touched a wall or a slope too steep to climb.
