# Echo Show 8 (1st Gen / CROWN) Home Assistant Smart Display & Voice Satellite

Reference architecture, flashing checklist, VACA configuration, and automatic return-to-context screen router for turning a 1st-generation Amazon Echo Show 8 (`CROWN`, MediaTek MT8183) into a local Home Assistant kiosk and voice satellite running LineageOS, VACA, and View Assist.

Full build write-ups on [Local Smart Home Guide](https://localsmarthomeguide.com/):
- **[Turning an Echo Show 8 into a local Home Assistant smart display](https://localsmarthomeguide.com/articles/echo-show-8-to-home-assistant-smart-display/)**
- **[Echo Show 8 on LineageOS as a Home Assistant voice satellite](https://localsmarthomeguide.com/articles/echo-show-8-lineageos-home-assistant-voice-satellite/)**

## What is in this repo

- [`docs/flashing-checklist.md`](docs/flashing-checklist.md) - Step-by-step `CROWN` verification, unlock/TWRP, Fire OS backup, LineageOS sideload, and VACA installation commands.
- [`packages/echo_activity_navigation.yaml`](packages/echo_activity_navigation.yaml) - Drop-in Home Assistant package for the automatic return-to-context screen router (`script.echo_show_return_to_context`) so transient screens (doorbell, camera, weather, timers, alerts) always return cleanly to either active cook mode or the default clock view.

## Live VACA baseline settings (1st-gen Echo Show 8, 1280×800)

| Setting | Value |
| --- | --- |
| Android / WebView | Android 11 (LineageOS) / WebView 146+ |
| Wake-word engine | `microWakeWord` |
| Wake sound | `None` (visual listening/speaking cue instead) |
| Wake threshold | `4.0` |
| Microphone gain | `6` |
| Voice / Music / Ducking volume | `3/7` / `12/15` / `1/10` |
| Screen brightness | `50`, auto-brightness on |
| Screen behavior | Always on; wake screen on wake word |
| Home screen | `/view-assist/clock` |
| View Assist screen mode | `hide_header_sidebar` |

> **Hardware caveat:** The 1st-gen Echo Show 8 on LineageOS does not have hardware echo cancellation, noise suppression, or auto gain. Loud music can drown out the wake word, so keeping a touch-to-talk mic button on the music bar is the reliable fallback.

## Hybrid voice safety rules

If you pair the display with an LLM Assist pipeline (e.g., Gemini + local Ollama fallback), keep deterministic local intents in front (`prefer_local_intents: true`) and enforce these rules:

1. Local intents handle timers, locks, garage, music, lists, reminders, and screen navigation.
2. Any local fallback LLM (Ollama) gets **no** Home Assistant control tools, so a device action can never fire twice if the primary provider times out mid-call.
3. Locks and garage doors require a second spoken confirmation within 30 seconds; alarm disarm is never exposed to voice.

## Home Assistant package layout

Point Home Assistant at `/config/packages`:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

Copy [`packages/echo_activity_navigation.yaml`](packages/echo_activity_navigation.yaml) into `/config/packages/`, update the `echo_view_assist_entity` and dashboard route variables to match your View Assist instance, validate config, and reload scripts.
