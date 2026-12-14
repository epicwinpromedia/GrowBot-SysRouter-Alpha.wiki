# Architecture

SysRouter is an experimental co-processing router and registry for GrowBot's software mind. Its design allows multiple intelligence engines to run alongside the existing creature agent without taking ownership of the body or changing the host's command behavior.

## Registration and execution flow

The system connects registered events, triggers, commands, capabilities, primitives, and engines:

1. A stream publishes a discrete event, such as a person's transcribed words or a creature reply.
2. A trigger decides when to invoke a command.
3. The command enters a capability, which composes one or more typed primitives.
4. An engine that provides a required primitive supplies a result.
5. The capability may publish an event, request an exposed command, or operate an attachment, subject to its permissions and configuration.

Registrations are validated before use. The registry has two layers, both built: a **kind registry** of contracts (what each kind of thing is and how a value of it is checked) and a **thing registry** of concrete registrations, each checked against its kind. One central validator (`src/validator.js`) checks registrations, plugin packages (SRP-1, stages V1–V11), FaceKits (EFK-1) and every engine reply. The runtime, the FaceKit Workshop, the Console and the `srp-validate` CLI all use it.

## Boundary and safety model

The host GrowBot layer remains the authority for its creature agent, reflexes, body, and commands. SysRouter reads only streams that the host exposes. It can request only commands that the host exposes, and the host's own command path decides what occurs. SysRouter never calls `think()` and never pre-empts or delays the existing brain path.

Probabilistic results are advisory. A capability selects among registered options; it does not invent an executable command. Trigger modes are:

- **Off:** do not run the trigger.
- **Shadow:** make and log a decision, but request no command. This is the default.
- **Live:** request a selected command through the host's exposed command path, subject to fitted gates and other checks.

Stop, halt, limp, and pause remain deterministic host behavior. Engine timeouts, missing keys, low confidence, and other failures are intended to fail back to existing behavior.

## Lanes and plugin isolation

- The **system lane** is reserved for the host's official features. It is privileged and sealed after initialization.
- The **third-party lane** is for plugin registrations on the person's own instance. A plugin receives only the streams, commands, engines, and resources it has been granted.

Plugins follow the [SRP-1 standard](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/standards/SRP-1-PLUGINS.md). The Emote plugin and its face content follow [EFK-1](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/standards/EFK-1-EMOTE-FACEKIT.md). Third-party executable code is isolated in a Worker or behind a URL rather than sharing the page's JavaScript scope.

## Reference capabilities

- **Fuzzy commands:** tries the existing deterministic readers first and can use configured decision engines to select from the commands the host exposed.
- **Emote:** the reference third-party plugin. It reads both speakers and selects one of 13 faces (EFK-1). Engines are told who spoke (`from: 'person' | 'creature'`). Its on-device engine is the 13-face n-gram `emote.ngram-v2`, which runs in a Worker with its model inlined and no network, behind a fitted gate. Hosted engines (Jev, Clef) can be compared with it on the same question in the Console. The small on-device sentiment model planned as its primary engine is not in v1.
- **Siren attachment:** a documented design example for a developer-owned sensor and actuator. It is not a shipped hardware feature.

The first two capabilities are implemented in shadow mode. Do not assume live command requests are wired into the production GrowBot application.

## Reading the design and implementation status

Start with the [mission](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/MISSION.md), then read the current [specification](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/SPEC.md). The [architecture document](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/ARCHITECTURE.md) (v3, accepted and submitted with v1) labels features as built, carried, new, proposed, or deferred. Check those labels and the code before treating a design rule as implemented.

The [requirements](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/REQUIREMENTS.md) link behavior to tests and evidence. The [threat model](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/THREAT-MODEL.md) describes limitations as well as mitigations.