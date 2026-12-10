# Configuration

SysRouter is disabled unless requested. Start with local engines and shadow mode. Hosted providers and live triggers are optional, and can disclose text or incur charges.

## URL flags

The reference reads these flags from the page URL and persists the setting according to the codebase's local-storage convention:

| Flag | Effect |
|---|---|
| `?sysrouter=1` | Enable the SysRouter reference on the staging or integrated page. |
| `?sysrouter=0` | Disable SysRouter; the host should behave as it does without the router. |
| `?sysroute=fuzzy:live,emote:off` | Set per-trigger modes. Supported modes are `off`, `shadow`, and `live`; `parallel` is accepted as an alias for `live`. |
| `?s1=cloudflare/clef-flash` | Add a configured hosted System One engine. A provider and credential lane must also be configured. |

These are reference implementation flags, not guaranteed settings on the production GrowBot site. Live mode should be used only in an explicitly integrated test environment where the host exposes the intended commands.

## Keys and provider lanes

The root [`env.example`](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/env.example) is the source of truth for environment variables. Copy it to `.env` for local tools and fill only what you need. `.env` is ignored by Git; never commit it or share its contents.

- `OPENROUTER_API_KEY` is used by benchmarks and the local proxy and is sent only to `openrouter.ai`.
- `TYPESAFE_API_KEY` is optional for direct TypeSafe access and is sent only to `api.typesafe.ai`.
- `SYSROUTER_URL` and `SYSROUTER_KEY` configure an optional user-owned service.
- `BASE_URL` and `MODEL` are read by the terminal agent harness and sent to the configured model host.
- `SYSROUTER_PROXY_PORT`, `SYSROUTER_ALLOW_ORIGIN`, and `SHADOW_MODEL` configure the local proxy. `SHADOW=1` enables its shadow logging option.

The hosted app cannot read files on your computer, so a local `.env` is not available to the browser. The browser's existing BYOK keys are stored in that browser's local storage and are readable by same-page scripts. To avoid putting a provider key in browser storage, use the `own` lane with a local proxy or your own service.

## Start the local proxy

From the repository root, configure the needed values in `.env`, then run:

```bash
node sysrouter/tools/proxy.mjs
```

The default port is 8787. The default allowed origins in `env.example` include `https://growbot.dev` and `http://localhost:8765`. Change the origin list only for pages you intend to use. The proxy binds to localhost and applies host and origin checks; do not expose it on a public interface without reviewing the proxy and threat-model documentation.

## Configure a staging deployment

The [`sysrouter/deploy/README.md`](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/deploy/README.md) describes the Cloudflare Pages and Worker staging setup. Store provider credentials as Worker secrets using Wrangler; do not place them in page source or commit them. Configure the Pages origin in the Worker allowlist, deploy the Worker, then deploy the Pages build. The staging page can point to the Worker through the Workshop's Engine & Own-Lane Proxy panel or `localStorage.pb_s1_url`.

## Privacy and cost

Journal rows are designed not to contain the original words, but a hosted engine still receives the text sent for its decision. Enabling a hosted engine can incur provider charges. Read the [threat model](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/THREAT-MODEL.md) and [key contract](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/SPEC.md#12-keys) before using personal data or paid providers.