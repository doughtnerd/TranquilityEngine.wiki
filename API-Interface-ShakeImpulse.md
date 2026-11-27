# Interface: ShakeImpulse

Defined in: [src/plugins/camera-shake/runtime/buffers.ts:11](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/buffers.ts#L11)

## Properties

### channel?

```ts
readonly channel?: string;
```

Defined in: [src/plugins/camera-shake/runtime/buffers.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/buffers.ts#L27)

The channel; `""` (default) is heard by every listener.

***

### dissipationDistance?

```ts
readonly dissipationDistance?: number;
```

Defined in: [src/plugins/camera-shake/runtime/buffers.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/buffers.ts#L23)

Beyond `radius` the strength falls to zero over this distance. Default 100.

***

### duration?

```ts
readonly duration?: number;
```

Defined in: [src/plugins/camera-shake/runtime/buffers.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/buffers.ts#L19)

Seconds; default the preset's.

***

### position

```ts
readonly position: Vec3Input;
```

Defined in: [src/plugins/camera-shake/runtime/buffers.ts:13](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/buffers.ts#L13)

Where it starts, in world space.

***

### preset?

```ts
readonly preset?: "recoil" | "bump" | "explosion" | "rumble";
```

Defined in: [src/plugins/camera-shake/runtime/buffers.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/buffers.ts#L17)

Its shape. Default `"bump"`.

***

### propagationSpeed?

```ts
readonly propagationSpeed?: number;
```

Defined in: [src/plugins/camera-shake/runtime/buffers.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/buffers.ts#L25)

World units a second it travels outward; 0 (default) reaches every listener at once.

***

### radius?

```ts
readonly radius?: number;
```

Defined in: [src/plugins/camera-shake/runtime/buffers.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/buffers.ts#L21)

Full strength within this distance. Default 0.

***

### velocity

```ts
readonly velocity: Vec3Input;
```

Defined in: [src/plugins/camera-shake/runtime/buffers.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/buffers.ts#L15)

Its direction times its force (force 1 moves the view about 0.25 world units).
