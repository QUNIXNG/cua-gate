# cua-gate

A Pi extension that scores screen changes **locally** before any screenshot, live screen watch, or video sampling reaches a model. Only frames that actually changed get sent.

One tool (`cua_look`), seven actions. Scoring reads pixels and computes a change integral plus peaks — no tokens spent. Frames that pass the threshold go to the vision model, optionally converted to text on the spot.

## Why a gate

"Grab a frame every few seconds and hand it to the model" is expensive and mostly useless: a paused video is identical, a loading bar changes constantly yet carries no information, a static page stays static. What matters is **the moments when something changes**.

Local scoring turns that into a pixel decision instead of a model decision:

- per-region change integral, emitted only above a threshold;
- peaks (new window, scene cut) weighted separately;
- a cooldown after each frame so one animation is not photographed repeatedly;
- a silent-timeout floor, so long quiet stretches still produce one frame.

## Actions

| Action | Purpose |
|---|---|
| `once` | Decide whether the current frame is worth keeping; `full=true` re-captures at native resolution (readable text, ~0.4 s more), `force=true` always writes it |
| `watch` | Continuous judgement, emitting frames on change / peak / cooldown, bounded by `count` |
| `live` | Continuous capture, returns a contact sheet of the changed frames; `stop=true` ends capture and releases ffmpeg |
| `scan` | Sample a video or a time span into a thumbnail grid (`cells` 4/6/9/12/16) — "which seconds of this clip matter" |
| `tap` | Send keyboard / mouse input (also the way around a broken injection path; used to seek in video) |
| `probe` | Check whether the local CUA MCP endpoint answers |
| `region` | Convert a measured on-screen box into capture coordinates; `apply` + `write` to persist |

Frequently used parameters: `region` (`bottom:25%`, `top:30%`, or `x,y,w,h`), `longEdge` (default 798, aligned to 42 px to save tokens), `profile` (`video` / `game` / `subtitle` / `auto`), `describe` (hand the frame to the vision bridge, ~15 s), `stats` (print the score distribution, for calibration).

## Install

```bash
pi install git:github.com/QUNIXNG/cua-gate
```

The runtime script must live in `~/.pi/agent/lib/cua-gate/` (or wherever `CUA_GATE_DIR` points). The entry file only assembles parameters, spawns `node cua-gate.mjs`, and returns the script's JSON. Scoring, capture, and input all live in the script, so problems reproduce outside Pi:

```bash
node ~/.pi/agent/lib/cua-gate/cua-gate.mjs once --mcp
```

## Layout

```text
cua-gate.ts                   entry: parameter schema + spawn + result relay
lib/cua-gate/cua-gate.mjs     scoring, capture, state, every action (~1.4k lines)
lib/cua-gate/frame-score.mjs  change scoring (integral / peak / cooldown)
live.mjs                      standalone runner for continuous capture
```

## Upstream

Continuous capture, frame selection, and the contact sheet in `live` reuse modules from [SAOS-3624/dsh-see-now](https://github.com/SAOS-3624/dsh-see-now) (Apache-2.0), consumed as `dsh-see-now@^0.2.9` from npm. The overlay window is disabled with `DSH_SEE_NO_WINDOW=1` (supported upstream since 0.2.4), so no private fork is needed. The overlay, voice, and DSH host integration are out of scope here.

## Requirements

- A Pi / PiDeck extension runtime.
- A reachable local CUA MCP service for screen capture.
- FFmpeg for video mode only.
- `CUA_GATE_DIR` overrides the runtime script directory; `CUA_GATE_STATE` overrides the state file (default `~/.pi/agent/lib/cua-gate/state.json`).
- `PIDECK_CUA_MCP_URL` sets the MCP endpoint and must be a loopback address (`127.0.0.1` / `localhost` / `::1`). Non-loopback hosts, URLs carrying credentials, and endpoint redirects are rejected outright, so the `Authorization` header never leaves the machine.

State, screenshots, and logs stay on the local machine.

## Version

Current `v0.2.5`. See [Releases](https://github.com/QUNIXNG/cua-gate/releases).

## License

No license declared for this repository; the `live` modules remain under upstream Apache-2.0.
