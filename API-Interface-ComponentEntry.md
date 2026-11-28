# Interface: ComponentEntry

Defined in: [src/engine/scene/SceneLoader.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L33)

## Properties

### data?

```ts
data?: Record<string, unknown>;
```

Defined in: [src/engine/scene/SceneLoader.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L37)

***

### enabled?

```ts
enabled?: boolean;
```

Defined in: [src/engine/scene/SceneLoader.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L36)

Start disabled (GameBehaviors and built-ins).

***

### type

```ts
type: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L34)

***

### worlds?

```ts
worlds?: string[];
```

Defined in: [src/engine/scene/SceneLoader.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L42)

Tags of the Worlds this instance is created in (ADR 0033 §3), overriding the component's own
`worlds` option. Works for data components too. Omitted: the component's option, else every World.
