# Sounds (`sounds`)

Choose how the goggles' button clicks sound and how loud the buzzer is: More → tinkerglass →
Mods → Sounds. Settings: **Melody / Mute**, **Buzzer volume** and **Apply to all sounds (G3 only)**.

| Choice | Move | Select | Back |
|---|---|---|---|
| Original | stock | stock | stock |
| Soft click | short, quiet click | rounder click | a little lower |
| Chime | single soft note | two notes, rising | two notes, falling |
| Bubble | short glide up | glide up | glide down |
| Wood | quick knock | marimba-like knock that dies away | the same, lower |
| Tick | very quiet high tick | tick | lower tick |
| Off | silent | silent | silent |

Default: Wood at 50 % volume (the slider: 100 % = as designed, Original at 100 % is exactly stock). Each set also has its own "connected" chime. Warnings (low battery, overheating, weak signal,
…), recording and every other sound keep their stock pattern in every choice. A new choice
applies at once and plays once as a preview; no restart.

On Goggles 3, **Apply to all sounds** is on by default and extends volume and Off to all buzzer
sounds, including low-battery warnings. Turn it off to keep DJI's warning volume at the stock level.
Goggles N3 ignores the setting, including any saved value, so Sounds leaves DJI's warning volume
unchanged even when the melody is set to **Off**.

How it works: the mod interposes `buzzer_play` (libapp_util.so) in `dji_glasses` and plays its
note lists ([patterns.h](patterns.h)) through DJI's own `BuzzerManager::playBack`, so the
buzzer is driven exactly as the stock UI drives it. For Apply to all sounds it also wraps
`gs_buzzer_playback`, the one function every note of DJI's player ends in, and scales the
duty of DJI's notes there (or sleeps through them for Off). Details and the options considered:
[docs/architecture.md](https://github.com/tinkerglass-org/tinkerglass/blob/main/docs/architecture.md#sounds).

Experimental until it has been checked on the goggles ([docs/safety.md](https://github.com/tinkerglass-org/tinkerglass/blob/main/docs/safety.md)).

On Goggles N3 firmware `01.00.0900`, custom Move and Back sounds worked in a bench test.
The manifest lists the two N3 versions supported by tinkerglass, `01.00.0900` and
`01.00.1500`; `01.00.1500` has passed only the static check. Warning tones have not
yet been tested on N3.
