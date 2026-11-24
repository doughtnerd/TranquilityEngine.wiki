# Type Alias: AnimatorWarpTarget

```ts
type AnimatorWarpTarget = 
  | {
  position?: Vector3;
  rotation?: Quaternion;
}
  | GameObject;
```

Defined in: [src/plugins/animation/runtime/types.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L196)

Where a motion-warp window should land (ADR 0372): a world position and yaw, or a node to read them from.
