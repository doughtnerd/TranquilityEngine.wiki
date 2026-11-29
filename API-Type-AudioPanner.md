# Type Alias: AudioPanner

```ts
type AudioPanner = "flat" | "equalPower" | "hrtf" | "bed" | "ambisonic";
```

Defined in: [src/plugins/audio/runtime/backendSeam.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backendSeam.ts#L69)

ADR 0162 (contract K0): which panner a voice is using. "flat" for a non-spatial voice, "equalPower" and "hrtf" as in
0157, "bed" for a distant voice mixed into its bus's ambisonic bed, "ambisonic" for an ambisonic clip (api-and-models §1.1).
