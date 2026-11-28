# Type Alias: ProjectSettingsInput

```ts
type ProjectSettingsInput = { [K in Exclude<keyof ProjectSettings, "audio">]?: ProjectSettings[K] extends object[] | string[] ? ProjectSettings[K] : ProjectSettings[K] extends object ? Partial<ProjectSettings[K]> : ProjectSettings[K] } & object;
```

Defined in: [src/engine/core/settings.ts:143](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L143)

## Type Declaration

### audio?

```ts
audio?: Record<string, unknown>;
```

The runtime's audio settings: `audio.json`'s runtime view, which hosts set with `projectWithAudio` (ADR 0344; a `project.json` `audio` section is refused there). Read leniently by `parseAudioSettings`; bad entries are reported, not fatal.
