# Operations and testing

SysRouter includes a no-key test suite, separate benchmark tooling, and a staging deployment path. Keep these environments distinct: the local test/demo path is not the production GrowBot application.

## Routine checks

From the repository root:

```bash
node sysrouter/test/run-all.mjs
node sysrouter/tools/srp-validate.mjs sysrouter/ext/_template
node sysrouter/tools/srp-validate.mjs sysrouter/ext/fuzzy
node sysrouter/tools/srp-validate.mjs sysrouter/ext/emote
```

The first command runs the SysRouter tests: 15 suites, including the mutation check, in which the tests must catch all 77 deliberately broken versions of the router. The others validate the three bundled plugin packages, and for emote its FaceKit content, as CI does. CI configuration is in [`.github/workflows/sysrouter.yml`](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/.github/workflows/sysrouter.yml).

After updating the read-only app snapshot, check integration anchors and reader compatibility:

```bash
node sysrouter/integration/apply.mjs --check
node sysrouter/test/test_readers_regression.mjs
```

Do not edit `app/` as if it were the live application source. The root README describes it as a read-only snapshot.

## Benchmarks

The benchmark suite can make paid hosted calls and should be run only with explicit credentials and a reviewed budget. From the `sysrouter/` directory, the main entry points documented in [`sysrouter/README.md`](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/README.md) are:

- `node bench/run.mjs` runs benchmark arms and is resumable.
- `node bench/run.mjs --local` runs the no-key arms.
- `node bench/browser.mjs` runs browser measurements and requires Playwright's Chromium.
- `node bench/report.mjs` rebuilds tables from already-collected files in `results/raw/` without network access.

The emote n-gram has its own pipeline, which needs no key or network:

- `node data/review-emote.mjs <sheet-rows.json>` imports B's review verdicts into `data/review/emote-review.json`.
- `node data/build-emote.mjs` builds emote dataset v2 (`data/v2/`). It refuses to run unless every line has a review verdict.
- `node bench/train-emote.mjs` trains `emote.ngram-v2`, fits its gate, regenerates the plugin's engine (`ext/emote/engines/ngram.js`) and writes `results/EMOTE-NGRAM.md`. Its figures are 5-fold cross-validated, because the model trains on every line.

Benchmark data sources, licenses, splits, and limitations are documented in the [data sheet](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/data/DATASHEET.md). Keep generated results and raw replies attributable to their data and provider configuration.

## Staging deployment

The deployment instructions are in [`sysrouter/deploy/README.md`](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/deploy/README.md). In summary:

1. Configure the Worker provider secret with Wrangler.
2. Set the exact Pages origin in the Worker allowlist and deploy the Worker.
3. Build the Pages output with `node sysrouter/deploy/build-pages.mjs`.
4. Deploy `sysrouter/deploy/dist` to the intended Cloudflare Pages project.
5. Verify the Worker health endpoint and test the staging surfaces.

Keep all keys in Worker secrets or a local ignored `.env`; do not commit credentials. Restrict allowed origins to the pages you intend to serve.

## Rollback and safety

SysRouter is off unless enabled. For a test page, `?sysrouter=0` disables the router. Trigger mode `off` disables a specific trigger, while `shadow` allows observation without requesting commands. The integration plan describes how the host-side insertions are guarded and removable; changes to the hosted app remain under its maintainer's control.

Stop a test if behavior is unexpected. Do not test live motion with an unattended robot or near people. Keep stop and halt paths deterministic and verify that the host's own safety behavior still works before any live integration.

## Operational references

- [Current test and benchmark instructions](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/README.md)
- [Integration plan and rollback notes](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/INTEGRATION.md)
- [Threat model and remaining limitations](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/sysrouter/THREAT-MODEL.md)
- [Contributing and license terms](https://github.com/epicwinpromedia/GrowBot-SysRouter-Alpha/blob/main/CONTRIBUTING.md)