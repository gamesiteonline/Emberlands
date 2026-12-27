# EMBERLANDS — Original Sound Library v1.0

**66 original sound assets · 32 kHz · 3.42 MiB game payload · no sample libraries or music**

A lightweight exploration sound system with synthesized environmental ambience and multi-layer Foley. These are original algorithmic approximations of natural sounds rather than field recordings or commercial sound effects. The generator and a per-file manifest are included. All assets are offered under a CC0-1.0 dedication to the extent copyright applies. No third-party audio or recognizable work was used.

## Game payload

| Group | Assets | Implementation |
|--|--:|--|
| Footsteps | 25 | Dirt, grass, stone, wood, mud; 5 separate randomized boot variations each |
| Movement | 13 | 3 jumps, 3 landings, 4 cloth, 3 gear |
| Wildlife | 6 | Individual bird calls; spawn as positional 3D audio with generous intervals |
| Horse | 8 | Four dirt and four stone hoof strikes; trigger actual gait events |
| Interactions | 5 | Relic, shard, beacon, physical object, latch |
| UI | 3 | Confirm, back, focus |
| Ambience | 6 | Stereo, periodic/gapless source, OGG Vorbis, 20–32 seconds each |

The 60 effects are 16-bit mono WAV for low-latency playback and potential spatial use. The 6 OGGs are stereo ambience loops; set loop in Godot explicitly. All source files are 32 kHz. Manifest records exact lengths, peaks, RMS, gain recommendation, license, file sizes and SHA-256.

## Quick integration in Godot 4.8

Copy this pack's `audio/` contents to `res://assets/soundpack/`. Copy `ember_audio.gd` into `res://scripts/ember_audio.gd`. Instantiate once from world scene after ready. The helper uses a maximum of five one-shot voices and two crossfading ambience voices — no per-frame allocation or network access.

```gdscript
var game_audio: Node
func _setup_audio() -> void:
    if headless:
        return
    game_audio = preload("res://scripts/ember_audio.gd").new()
    add_child(game_audio)
    game_audio.set_region("wildlands")
    player.footstep.connect(func():
        if game_audio:
            var surface = "mud" if player.swimming_warning else "grass"
            game_audio.play_footstep(surface, player.is_running))
```

Replace the previous single-step signal callback rather than keep both connected. Use actual physics/collision or terrain map classification where available to choose dirt, stone, wood, grass or mud. The helper picks a different random take each consecutive step; vary pitch subtly. Never trigger steps every frame.

- Call `game_audio.play_jump()` once on accepted jump and `game_audio.play_land(impact)` once on transition from airborne to grounded, with impact normalized 0..1.
- On successful **new** relic/shard collection, call `play_event("relic")` or `play_event("shard")`. Call `play_event("beacon")` only at activation.
- Region keys: `wildlands`, `stormcrest`, `coast`, `river`, `sunken_temple`, `ember`; select when region changes rather than every frame. Fade between beds over 2.8 s.
- Other events: `interact`, `lock_open`, `confirm`, `back`, `focus`. Cloth and gear triggers should be sparse; they are optional.
- For horse sounds, call `play_hoof("dirt")` once per actual contact, not an arbitrary fixed loop. No horseback effects are required unless mounted gameplay exists.
- For distant wildlife or environmental spots use an `AudioStreamPlayer3D`, mono bird calls, and low volume with attenuation; do not continuously loop individual calls. The global forest bed already has subtle bird ambience.
- Set `enabled=false` and `stop_all()` to mute. Re-enable before `set_region()`; adjust `ambience_gain_db` and `sfx_gain_db` if needed. UI and gameplay sound should remain below clipping under worst-case mixing; leave headroom and use an optional Master limiter.
- If not using helper, duplicate an imported OGG stream and set its `loop=true` and `loop_offset=0.0` before assigning it to AudioStreamPlayer. WAV files are one-shots.

## Verification and limitations

`verify_audio.py` checks every checksum, FFmpeg full decode, rate/channels, exact duration (within 25 ms), finite signal, peak/RMS, and loop wrap. `verification.json` is the generated measurement report. Godot test project imports actual assets and exercises resources/helpers in headless mode; report available in `godot-qa.txt`. The headless engine cannot establish subjective realism or physical Android acoustic output. A native device listening test remains important. No paid sources or external publishing.

## Reproduce

Python 3 + NumPy + SciPy; FFmpeg with Vorbis encoder and FFprobe. Run:

```bash
OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 python generate_audio.py
python verify_audio.py
```

The synthesis uses a fixed random seed. Ambience sources are built with periodic FFT-filtered noise and wrapped events; OGG decode seam is checked separately.

## Additional weather ambience (development)
Source-only weather update adds one original, deterministic 22.05 kHz mono
10-second rain-bed OGG (filtered periodic noise and droplet transients; no
music or external audio), generated by `tools/generate_rain.py`. Its playback
is independently capped at one loop and fades with rainfall/cover. The original
66-asset manifest above remains unchanged; the rain asset is documented
separately in `WEATHER-EXPOSURE.md`.

## Lodge and shallow-water Foley
Ten original, non-musical 24 kHz mono effects, generated by tools/generate_lodge_foley.py. Door hinge and endpoint, seat and rest events, and actual grounded wading footsteps are transaction/state gated and share the existing 5-voice limit. See lodge-foley-provenance.json and LODGE-FOLEY.md.
