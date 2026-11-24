# Interface: NavRaycastHit

Defined in: [src/plugins/navigation/runtime/Navigation.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/Navigation.ts#L21)

## Properties

### hit

```ts
hit: boolean;
```

Defined in: [src/plugins/navigation/runtime/Navigation.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/Navigation.ts#L23)

Something (a navmesh edge) blocked the way before `to`.

***

### normal

```ts
normal: Vector3;
```

Defined in: [src/plugins/navigation/runtime/Navigation.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/Navigation.ts#L27)

The blocking edge's normal (zero when not hit).

***

### point

```ts
point: Vector3;
```

Defined in: [src/plugins/navigation/runtime/Navigation.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/Navigation.ts#L25)

Where the walk stopped.

***

### t

```ts
t: number;
```

Defined in: [src/plugins/navigation/runtime/Navigation.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/Navigation.ts#L29)

Fraction of the way travelled.
