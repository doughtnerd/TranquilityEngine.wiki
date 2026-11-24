# Type Alias: ParticleQuality

```ts
type ParticleQuality = "low" | "medium" | "high";
```

Defined in: [src/engine/core/graphics.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L48)

Particle budget (ADR 0057): low/medium/high multiply every ParticleSystem's emission rate and
max particles by `PARTICLE_SCALE`.
