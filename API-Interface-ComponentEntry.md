# Interface: ComponentEntry

Defined in: [src/engine/scene/SceneLoader.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L35)

## Properties

### data?

```ts
data?: Record<string, unknown>;
```

Defined in: [src/engine/scene/SceneLoader.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L39)

***

### enabled?

```ts
enabled?: boolean;
```

Defined in: [src/engine/scene/SceneLoader.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L38)

Start disabled (GameBehaviors and built-ins).

***

### type

```ts
type: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L36)

***

### worlds?

```ts
worlds?: string[];
```

Defined in: [src/engine/scene/SceneLoader.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L44)

Tags of the Worlds this instance is created in (ADR 0033 §3), overriding the component's own
`worlds` option. Works for data components too. Omitted: the component's option, else every World.
