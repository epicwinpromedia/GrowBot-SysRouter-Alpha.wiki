# GrowBot SysRouter Alpha Wiki

GrowBot combines an open robot build with an experimental co-processing router for its software mind. This Wiki is a guide to the repository, its current boundaries, and the safest way to try the available work.

## Start here

- [Project overview](Project-Overview) explains what is in this repository and what is experimental.
- [Getting started](Getting-Started) covers the no-key SysRouter demo and the standard robot build.
- [Architecture](Architecture) describes the router boundary, lanes, plugins, and current implementation status.
- [Configuration](Configuration) documents flags, model keys, and the local proxy.
- [Troubleshooting](Troubleshooting) covers common setup, hardware, and test problems.
- [Operations and testing](Operations-and-Testing) explains repeatable tests, benchmarks, and staging deployment.

## Quick start: SysRouter

From the repository root, use Node.js to run the no-key test suite and local demo:

```bash
node sysrouter/test/run-all.mjs
node sysrouter/tools/serve.mjs
```

Open `http://localhost:8765/sysrouter/demo/` for the bench, `http://localhost:8765/sysrouter/panel/` for the plugin panel, or `http://localhost:8765/sysrouter/ext/emote/surface/` for the Emote FaceKit Workshop.

## Quick start: robot build

The standard body uses a Raspberry Pi Pico 2 W, two standard 180-degree servos, a servo driver, four AA batteries, and a phone. Start with the repository's [bill of materials](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/BOM.md) and [build guide](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/BUILD.md). The full illustrated installer is at [growbot.dev/build](https://growbot.dev/build).

## Important project status

SysRouter is an Alpha proposal and reference implementation. It is not the hosted GrowBot brain and is not a drop-in replacement for the existing behavior. The reference starts disabled and its triggers default to shadow mode, which records decisions without requesting commands. Live behavior depends on explicit integration and exposed command paths; do not infer that a staging build is the production app.

The repository's root [README](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/README.md) and the documents under [`sysrouter/`](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/tree/main/sysrouter) are the detailed source of truth. When this Wiki and the code disagree, prefer the implementation and its tests, then report the discrepancy.

## Repository map

- `sysrouter/` contains the router design, reference implementation, standards, tests, benchmark code, results, and staging deployment.
- `firmware/`, `hardware/`, and root `BUILD.md` describe the Pico firmware and physical robot.
- `agent-harness/` contains a terminal-based agent example.
- `policy/` and `ports/` contain additional movement and porting work.
- `app/` is a read-only snapshot of the hosted GrowBot app. The integration plan does not treat it as an editable source.

## License

Code is licensed under PolyForm Noncommercial 1.0.0. Hardware and documentation are licensed under CC BY-NC 4.0. Third-party benchmark data retains the licenses listed in the [data sheet](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/data/DATASHEET.md). See the repository's [license files](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/README.md#license) before reuse.