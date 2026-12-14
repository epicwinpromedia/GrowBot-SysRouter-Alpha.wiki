# Project overview

GrowBot is a phone-brained, small-body robot project. This repository brings together build and firmware material with a separate experimental project: GrowBot System Router (SysRouter), a co-processing router and registry for the creature's software mind.

## What this repository contains

- **Robot build:** the standard Pico 2 W body, parts list, firmware, printable body, and phone setup.
- **SysRouter Alpha:** a browser ES-module reference implementation, written specification, plugin standards, tests, benchmark data, threat model, integration proposals, and a Cloudflare staging package.
- **Agent harness:** a terminal example for running a local or hosted language model with bounded body abstractions and memory rules.
- **Related work:** movement policies, ports, and hardware examples.

The repository [README](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/README.md) is the authoritative index. The SysRouter reading order and document map are in [`sysrouter/README.md`](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/README.md).

## What SysRouter does

SysRouter lets registered engines provide typed primitives. Developers compose primitives into capabilities, expose capabilities through commands, and bind triggers to events in streams. Example engines include deterministic readers, on-device models, hosted decision models, APIs, and developer-owned hardware attachments.

The reference implementation includes two shadow-first capabilities:

- **Fuzzy commands** can identify a phrasing of an exposed GrowBot command that the existing deterministic readers did not match.
- **Emote** is the reference third-party plugin. It reads the person's speech and the creature's replies, knowing who spoke, and selects one of 13 faces alongside the dialogue. Its on-device engine is the 13-face n-gram, the MVP pace car and fallback.

A siren attachment is a documented design example, not a shipped product feature.

## System boundary

SysRouter is designed to run beside GrowBot's existing layer, not in front of it. It reads only streams that the host explicitly exposes. It can reach the host only by requesting commands the host chose to expose. The host's own command path remains responsible for behavior and safety. SysRouter does not call `think()`, replace the creature agent, or take ownership of the body.

The [mission](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/MISSION.md) explains the intent and vocabulary. The [requirements](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/REQUIREMENTS.md) and [threat model](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/THREAT-MODEL.md) define the constraints and residual risks.

## Alpha status and caveats

This is the v1 submission (2026-12-13). Everything listed above is built and tested: `node sysrouter/test/run-all.mjs` runs 15 suites, and the tests catch all 77 deliberately broken versions of the router. The small on-device sentiment model planned as emote's primary engine is not part of v1.

The repository includes both implemented behavior and design proposals. Each SysRouter document uses status labels such as built, specified, differs, proposal, or open; check the status in the source document before relying on a feature. The architecture document (v3) and the SRP-1 and EFK-1 standards are accepted and submitted with v1. The specification has not yet been rewritten in the architecture's structure; its `[built]` labels say what the code does.

Some hardware and network limitations are outside the router's boundary. The threat model notes that the relay's pairing code acts as a password, the browser page is one JavaScript scope, and an attachment's hardware may act independently of the router. This project does not claim that the full robot or hosted application is secure.

## Source documents

- [Mission and vocabulary](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/MISSION.md)
- [Architecture (v3)](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/ARCHITECTURE.md)
- [Normative SysRouter specification](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/SPEC.md)
- [SRP-1 plugin standard](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/standards/SRP-1-PLUGINS.md)
- [EFK-1 Emote FaceKit standard](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/standards/EFK-1-EMOTE-FACEKIT.md)
- [Integration plan](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/INTEGRATION.md)
- [Measured results](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/RESULTS.md)