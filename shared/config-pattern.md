# Config Pattern

## Config Location
`.hunyuan-podcast/config.json` (relative to cwd)

## Default Config
```json
{
  "outputMode": "inline",
  "language": null,
  "defaultMode": "quick_insight",
  "defaultVoices": ["zixin", "acan"]
}
```

## Step 0: Zero-Question Boot
- **First run**: Silently create `.hunyuan-podcast/config.json` with defaults. Do NOT ask any questions.
- **Existing file**: Read silently, proceed with stored values.
- **Reconfigure**: Only when user explicitly asks to change settings.

## Config Fields
| Field | Type | Default | Description |
|-------|------|---------|-------------|
| outputMode | string | "inline" | "inline" (show in chat), "download" (save file), "both" |
| language | string | null | Auto-detect from user language. null = auto |
| defaultMode | string | "quick_insight" | Default podcast mode |
| defaultVoices | string[] | ["zixin","acan"] | Default voice selection |

## Config Update
After each successful podcast generation, update config with the user's choices:
- language (if detected)
- defaultMode (if changed)
- defaultVoices (if changed)

## Artifact Naming
- Slug: 2-5 words from topic, lowercase, hyphens, keep CJK characters
- Dedup: If file exists, append -2, -3, etc.
- Save to cwd, never ~/Downloads/
