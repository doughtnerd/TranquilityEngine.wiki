# Type Alias: ParticleQuality

```ts
type ParticleQuality = "low" | "medium" | "high";
```

Defined in: [src/engine/core/graphics.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L71)

Particle budget (ADR 0057): low/medium/high multiply every ParticleSystem's emission rates and
bursts by `PARTICLE_SCALE`. Each emitter's particle limit stays as authored (ADR 0251, 0611).
