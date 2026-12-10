# Troubleshooting

## The Pico does not appear as a drive

Hold BOOTSEL while connecting the Pico to USB. The board should expose an `RP2350` drive. Try a known data-capable USB cable and another USB port. The full install steps are in [`firmware/README.md`](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/firmware/README.md).

## The Pico will not connect to Wi-Fi

The standard firmware expects a 2.4 GHz network. Check the network name and password in `secrets.py`, then reset the board and inspect its REPL output. The manual install does not set up the optional `GrowBot-Setup-xxxxxx` travel network; use the [web build installer](https://growbot.dev/build) for that flow.

Never publish `secrets.py` or post Wi-Fi credentials in an issue.

## The legs do not move or the board resets

The servos need battery power; USB alone will not move them. Check that the battery holder is connected to the servo board terminals, not to the Pico pins, and that all four cells are fresh or fully charged and the same type. A weak cell or voltage drop under load can brown out the Pico.

Confirm that the servos are standard 180-degree positional servos. Continuous-rotation servos interpret the control signal as speed and will not hold a position. The [`BOM.md`](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/BOM.md) lists the supported parts and power cautions.

## Both legs move in opposite directions

The two legs are mirror-mounted. For the standard build, the two angle values should add up to 180 degrees for both legs to move together. Check the calibration and left/right servo wiring in [BUILD.md](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/BUILD.md#which-leg-is-which-and-which-way-is-forward).

## SysRouter tests fail

Run the test suite from the repository root with:

```bash
node sysrouter/test/run-all.mjs
```

The suite uses Node scripts and the standard no-key path does not require `npm install`. Read the first failing test and its output. For integration assumptions, run `node sysrouter/integration/apply.mjs --check` and `node sysrouter/test/test_readers_regression.mjs`; these check compatibility against the repository's current `app/` snapshot.

On Windows, if the runner reports a missing module path that starts with `C:\C:\`, the bundled runner has a path-resolution issue. Run a specific suite directly from the repository root, for example `node .\sysrouter\test\test_router.mjs`, while diagnosing the runner issue.

## The local demo does not load

Start `node sysrouter/tools/serve.mjs` from the repository root and use the exact local address it prints. The default bench address is `http://localhost:8765/sysrouter/demo/`. If port 8765 is already in use, stop the other local server or consult the serve tool's options in [`sysrouter/tools/serve.mjs`](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/tools/serve.mjs).

## A hosted engine returns no decision

Check that the engine is explicitly selected, the intended key lane is configured, and the key is valid for that provider. A local `.env` is read by local tools and is not visible to a hosted browser page. Missing credentials, timeouts, low confidence, or a model without a fitted gate can correctly result in no command request.

Do not paste a key into an issue or chat. Review [Configuration](Configuration), the [key section of the spec](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/SPEC.md#12-keys), and the [threat model](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/THREAT-MODEL.md).