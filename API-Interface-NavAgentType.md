# Interface: NavAgentType

Defined in: [src/engine/nav/settings.ts:122](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L122)

One agent type (`NavAgentSettings`). Up to 32 walking types get navmeshes.

## Properties

### areaCosts

```ts
areaCosts: NavAreaCost[];
```

Defined in: [src/engine/nav/settings.ts:135](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L135)

Every agent of the type starts with these.

***

### avoidance

```ts
avoidance: NavAvoidanceSettings | null;
```

Defined in: [src/engine/nav/settings.ts:131](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L131)

null: no avoidance.

***

### canFly

```ts
canFly: boolean;
```

Defined in: [src/engine/nav/settings.ts:128](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L128)

***

### canWalk

```ts
canWalk: boolean;
```

Defined in: [src/engine/nav/settings.ts:126](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L126)

***

### flight

```ts
flight: NavFlightSettings;
```

Defined in: [src/engine/nav/settings.ts:129](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L129)

***

### id

```ts
id: string;
```

Defined in: [src/engine/nav/settings.ts:124](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L124)

Stable id (a UUID); what bakes and agents refer to.

***

### joinGroups

```ts
joinGroups: boolean;
```

Defined in: [src/engine/nav/settings.ts:133](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L133)

Lone agents of this type may join groups going to the same place.

***

### name

```ts
name: string;
```

Defined in: [src/engine/nav/settings.ts:125](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L125)

***

### walk

```ts
walk: NavWalkSettings;
```

Defined in: [src/engine/nav/settings.ts:127](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L127)
