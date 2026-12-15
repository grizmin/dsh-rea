<p align="center">
  <img src="assets/readme/hero.svg" width="100%" alt="dsh-rea — Full REA 7.1.0 (285 tools, 6 prompts, original skill) for DeepSeek Harness with 0 KB prompt overhead until /rea is run"/>
</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh.md">中文</a> ·
  <a href="#install">Install</a> ·
  <a href="#commands">Commands</a> ·
  <a href="#categories">Categories</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#verification">Verification</a>
</p>

Full [REA](https://github.com/morluto/rea) **7.1.0** MCP tools (285 tools), all 6 original MCP prompts with dynamic completions, and the version-matched `reverse-engineer-anything` skill for **DeepSeek Harness** — with **0 KB** of REA tool schemas in ordinary chats until you run `/rea`.

## Proof at a glance

| Mode | Model-side tool JSON | SDK prompt text | When |
|---|---:|---:|---|
| **Gated (default)** | **0 B** | **0 B** | Every chat before `/rea` (or after `/rea off`) |
| **Native (`native` category)** | 126,294 B (97 tools) | 0 B | After `/rea on native` (~69% smaller than full) |
| **Native (all categories)** | 411,766 B (285 tools) | 0 B | After `/rea on all` |
| **PTC (`all` categories)** | 944 B (`run_code`) | 239,889 B | When DSH tools preset uses PTC |

Measured on REA `7.1.0` with `node verify/measure.mjs` and `verify/integration.mjs` (bytes, not tokenizer counts). Verification suite: **169/169** unit/harness tests, **36/36** differential parity checks, **10/10** lazy-exposure checks, **12/12** HTTP/Connection checks.

---

## Install

Install from npm (recommended) or from a GitHub Release tarball:

```text
@jwbo6/dsh-rea
```

```text
https://github.com/JeremyWangCY/dsh-rea/releases/download/v7.1.0/jwbo6-dsh-rea-7.1.0.tgz
```

- **Package scope:** `@jwbo6/dsh-rea` (the unscoped `dsh-rea` on npm is an unrelated package).
- **DSH compatibility:** `engines.dsh` accepts `0.1.5-rc.3`, `0.2.0` / `0.2.1` / `0.2.2`, `0.2.3-alpha.2`, and `0.3.0` (`^0.3.0-alpha.1`, including `0.3.0-rc.2`). `@deepseek-ai/dsh-*` services are peer dependencies supplied by the DSH host.
- **Node requirement:** `^22.23.4 || ^24.22.1 || >=26.12.1` (read from `rea-agents`; Node 23/25 are refused before spawning, or configure `nodeCommand`).
- **Upgrading from pre-v0.5:** Restart DSH once so the Host picks up the client bundle metadata; `0.5+` and `7.x` reuse the same bundle entry.

---

## Commands

Run `/rea` in the composer when a session needs reverse engineering:

```text
/rea                       reveal defaultCategories (all, unless narrowed)
/rea look at this apk      reveal defaultCategories and forward your request verbatim
/rea on native,android     reveal only the listed categories (comma or space separated)
/rea add web               add web to the currently revealed categories
/rea on all                reveal every category
/rea off                   re-mask the catalog for this session
/rea status                show loaded categories, tool count, KB, and remaining categories
/rea list                  describe every category with tool count and size (* = loaded)
```

A resolved slash command never reaches the model, so `/rea <request>` reveals first and enqueues `<request>` as an ordinary user message on the same turn. Unknown category lists are rejected whole; `/rea on this binary` is forwarded as a request because `this` and `binary` are not category IDs.

---

## How it works

<p align="center">
  <img src="assets/readme/gate-architecture.svg" width="100%" alt="dsh-rea architecture: per-agent gate masks schemas while keeping one upstream REA 7.1.0 process and /dsh-rea-prompts HTTP route live"/>
</p>

- **Per-agent masking:** Each agent starts with a `tools.restrict({ deny })` mask covering `mcp__rea__*`. Native schemas and PTC SDK text both project from the same scoped view.
- **On-demand skill:** The `reverse-engineer-anything` skill (v63, 8 reference docs) registers once on the first reveal and unregisters when the last revealed session runs `/rea off`.
- **Session resume:** Resumed sessions replay `command/run` and successful `rea_load`/`rea_unload` records in order. Bare `/rea` replays through the current `defaultCategories`. Unreadable history fails closed (stays hidden).
- **Shared prompt templates (`/` menu):** All 6 original MCP prompts (`investigate_feature`, `compare_application_versions`, `verify_reconstruction`, `trace_crash`, `audit_residual_unknowns`, `prepare_bounded_process_capture`) and their 25 arguments + dynamic completions run on the Host's HTTP carrier behind the Connection trust fence, sharing the same REA process and target/Evidence ledger. Previews never execute analysis; insertion only writes to your draft.

---

## Categories

Every upstream tool belongs to one category (`test/categories.test.mjs` fails if a new REA release leaves any tool unmapped in `other`). Measured on REA `7.1.0`:

| Category | Tools | Schema bytes | Focus |
|---|---:|---:|---|
| `native` | 97 | 126,294 | Procedures, strings, xrefs, decompile, PE/ELF/Go/Rust |
| `reconstruction` | 39 | 62,092 | App graphs, feature tracing, comparison, Evidence |
| `android` | 33 | 38,724 | APK/DEX, resources, apktool, adb |
| `web` | 32 | 65,987 | Pages, bundles, JS runtime, browser, Electron |
| `dynamic` | 26 | 32,521 | Frida, debugger, process capture/sampling |
| `firmware` | 16 | 31,479 | Firmware regions, signatures, SQLite, UEFI/NVRAM |
| `apple` | 14 | 11,890 | ObjC/Swift, Mach-O, plists, asset catalogs |
| `managed` | 13 | 24,059 | .NET, BAML, Protobuf, Java, IL2CPP, pyc, BEAM |
| `providers` | 7 | 5,908 | Cutter, rizin, JEB front-ends |
| `capture` | 6 | 8,601 | Packet/signal recordings (Linux-only upstream) |
| `wasm` | 2 | 3,925 | WebAssembly artifacts and interfaces |

*(Rows sum to 411,480 B; plus 286 B of JSON array punctuation = 411,766 B.)*

Recommended Windows native profile (hides Linux-only `capture` tools):

```yaml
- id: dsh-rea
  config:
    defaultCategories: [native]
    keywordCategories: [native]
    alwaysDeny: [capture]
```

Optional self-loading: set `modelLoader: true` (lazy mode only) to expose `rea_load({ categories })` and `rea_unload()` so the model can add up to `loaderMaxPerCall` (default `3`) categories per call.

---

## Configuration

| Key | Default | Description |
|---|---|---|
| `enabled` | `true` | Enable or disable the plugin |
| `serverName` | `rea` | MCP server name (`mcp__rea__*` prefix) |
| `exposure` | `lazy` | `lazy` (gate until `/rea`) or `always` (always expose all) |
| `keywordUnlock` | `false` | Opt-in keyword auto-reveal on user messages |
| `defaultCategories` | `['all']` | Categories revealed by bare `/rea` or `/rea <request>` |
| `keywordCategories` | `['native']` | Categories revealed when `keywordUnlock: true` |
| `alwaysDeny` | `[]` | Categories never revealed (lazy mode only) |
| `modelLoader` | `false` | Expose `rea_load` / `rea_unload` to the model |
| `loaderMaxPerCall` | `3` | Max new categories per `rea_load` call |
| `nodeCommand` | `""` | Custom Node executable path if host Node is unsupported |
| `env` | `{}` | Extra environment variables passed to REA |
| `toolCallTimeoutMs` | `300000` | MCP call timeout (ms) |
| `failOnStartupError` | `true` | Fail activation if REA cannot start |

---

## Verification & Limits

- **Unit & harness (`pnpm test`):** 169 tests covering gate masking, log replay, `/rea` directive parsing, category coverage against live `rea-agents`, `rea_load`/`rea_unload`, skill lifespan, client `/` bundle, and Node version gating.
- **Differential parity (`pnpm verify`):** Runs native Cordis `ToolRuntime`, DSH worker-thread PTC, and a direct MCP client side by side across all 285 tools, 6 prompts, provider completions, over-budget `agent-budget-summary` + `resource_link` delivery, retained-evidence views, error propagation, and cancellation.
- **Lazy exposure (`pnpm verify:lazy`):** 10 checks against real `dsh-system-prompt`, `dsh-tools`, `dsh-skill`, and `dsh-commands`.
- **HTTP carrier (`pnpm verify:connection`):** 12 checks against real `WebServer` + `Connection` trust fence.
- **Vendored bridge (`lib/vendor/mcp-bridge.js`):** Verbatim MIT copy of `@deepseek-ai/dsh-mcp-client` with three reviewed patches (`onClient` hook, `cordis.root` symbol fallback, and stdio exit/stderr diagnostics), verified byte-for-byte in `test/plugin.test.mjs`.
- **Not claimed:** Execution parity across all 285 tools or external engines (IDA, Ghidra, Hopper, JEB, ADB, Frida), mid-flight cancellation of heavy engines, or identical LLM reasoning between native and PTC.

### Upgrading pinned REA

```sh
pnpm add rea-agents@<new-version>
node verify/measure.mjs
pnpm test && pnpm verify && pnpm verify:lazy && pnpm verify:connection
```

## License

MIT. Upstream [REA](https://github.com/morluto/rea) (`rea-agents`) is MIT by morluto and contributors.
