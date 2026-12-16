# dsh-envsel v0.3.2

Compatibility release for DeepSeek Harness **0.3.0-rc.2**. No behavior change.

## Why

DSH 0.3.0-rc.2 refuses to load a plugin whose declared DSH requirements exclude
the running runtime. Envsel 0.3.1 declared `^0.1.7-rc.1 || ^0.2.0-rc.1` on all
18 `@deepseek-ai/dsh-*` peers and had no `engines.dsh`, so the launcher skipped
the whole bundle at startup:

```
dsh: skipping profile bundle "@beihaizb/dsh-envsel": Error: Plugin @beihaizb/dsh-envsel@0.3.1 is incompatible with dsh 0.3.0-rc.2 ...
```

DSH 0.3.0 also ships the client shell on React 19 and turns
`@deepseek-ai/dsh-client-ui-primitives` (and `ui-slots`/`ui-dockkit`) into
`immediately` dynamic client packages. Envsel's browser bundle loads icons from
`ui-primitives`, so the module graph needs to know that dependency.

## What changed

- **Declarations.** Added `engines.dsh: ^0.3.0-rc.2`; every `@deepseek-ai/dsh-*`
  peer is now `^0.3.0-rc.2`; `@deepseek-ai/cordis` is `~4.2.0`; `react` peer is
  `^19.3.1`. Dev dependencies pin the matching `0.3.0-rc.2` packages, React
  19.3.1 and `@types/react ~19.3`, and the client bundle is rebuilt from those
  types.
- **Client module ordering.** `package.json` now declares
  `dsh.client.external: ["@deepseek-ai/dsh-client-ui-primitives"]`, so DSH's
  module graph orders the now-dynamic primitives row before envsel. The runtime
  `require()` set is unchanged (`react`, `react/jsx-runtime`,
  `@deepseek-ai/dsh-client-ui-primitives`).
- **Host code untouched.** `ctx.tools.register(defineTool(...))`,
  `ctx.commands.register`, `ctx.shellEnv.register`, `systemPrompt.context`,
  `ctx.sessions.get`, the Typert Remote (`@Remote`, `./typert` manifest,
  `ctx.remote.$mount`, strict codecs) and the session helpers are all still
  accepted by 0.3.0-rc.2. The runtime-context text provider still receives the
  assembling agent: `@deepseek-ai/dsh-agent` still augments
  `AssembleContext` with `agent` and the agent loop passes it through
  `assembleContextFor()`.
- **Docs.** Requirements, the compatibility matrix and the known-limitations
  section now say 0.3.0-rc.2+; DSH 0.2.x and 0.1.7-rc users stay on 0.3.1.

## Verification

- `pnpm run typecheck`, `pnpm test` (40 tests) and `pnpm run build` all pass
  against the 0.3.0-rc.2 dependency set.
- In an isolated `dsh --profile web-dev` instance on 0.3.0-rc.2 (port 3099):
  the bundle loads with no compatibility skip; the header dropdown lists conda,
  R and CLI entries and sets Python/R slots (`/api/envsel/*`); `/env` returns
  the current selection; the selected environment reaches the model's runtime
  context block (`Session Python env (user-selected): scRNAv2 …`) and its
  `session_env` tool; selections survive a page reload.

## Upgrade

```sh
dsh plugin --profile web add @beihaizb/dsh-envsel@0.3.2
```

Then restart `dsh web`.
