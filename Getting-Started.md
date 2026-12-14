# Getting started

This page covers two independent paths: trying SysRouter's local demo and building the physical GrowBot body. You do not need API credentials to run the basic tests or demo.

## Try the SysRouter demo

### Requirements

- A checkout of this repository.
- Node.js with ES module support.
- No `npm install` and no API key for the standard test suite and local demo.

### Run tests and serve the demo

Run these commands from the repository root:

```bash
node sysrouter/test/run-all.mjs
node sysrouter/tools/serve.mjs
```

The local server prints its address. Open the corresponding pages:

- Bench: `http://localhost:8765/sysrouter/demo/`
- SysRouter Console (plugins, kind registry, models): `http://localhost:8765/sysrouter/panel/`
- Emote FaceKit Workshop: `http://localhost:8765/sysrouter/ext/emote/surface/`

The bench lets you enter sample speech and inspect engine decisions and journal rows. The Console lets you install, activate and configure plugins, browse the kind registry, and run registered models side by side on a question. The Workshop lets you try FaceKits and type lines as the person or the creature, and see which face the on-device n-gram picks. The no-key path uses local engines; hosted engines require separate configuration. The demo is a development surface, not evidence that the production GrowBot app has adopted SysRouter.

For code layout and the benchmark workflow, see [`sysrouter/README.md`](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/README.md).

## Build the standard robot

The standard body uses a Pico 2 W and two standard 180-degree servos. Use the complete [parts list](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/BOM.md) and [build guide](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/BUILD.md). The illustrated browser installer at [growbot.dev/build](https://growbot.dev/build) is the easiest path.

For a manual firmware install:

1. Hold BOOTSEL while connecting the Pico by USB, then copy `firmware/micropython-pico2w.uf2` to the `RP2350` drive.
2. Copy `firmware/secrets.example.py` to `secrets.py` on your computer and enter the Wi-Fi credentials. The Pico connects to 2.4 GHz Wi-Fi.
3. Install `mpremote` with `pip install mpremote`, then from the `firmware/` directory copy `PicoRobotics.py`, `act_engine.py`, `secrets.py`, and `relay_chip.py` to the board. The firmware file is installed as `main.py`.
4. Reset the board, open the REPL, and record the displayed `gb-xxxxxx` pairing code.
5. Finish phone pairing using step 4 of [BUILD.md](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/BUILD.md).

Never commit `secrets.py` or real Wi-Fi credentials. The repository's [`.gitignore`](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/.gitignore) excludes the generated firmware secrets file.

## Before enabling hosted models

Hosted engines are optional and can send input text to an external provider. Start with the local no-key path. If you choose a hosted engine, read [Configuration](Configuration) and the [threat model](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/THREAT-MODEL.md) first. Do not paste credentials into chat, commit them, or assume a local `.env` file is visible to a hosted web page.

## More setup guides

- [Firmware installation and changes](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/firmware/README.md)
- [Parts and power requirements](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/BOM.md)
- [Porting to another robot](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/PORTING.md)
- [Terminal agent harness](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/agent-harness/README.md)