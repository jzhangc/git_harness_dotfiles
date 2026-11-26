# OpenCode V1 → V2 Migration Report

- **Date:** 2026-11-15
- **OpenCode version (runtime):** v2.2.7 (confirmed via `opencode --version`)
- **Config location:** `~/.config/opencode/`
- **Task:** Migrate the V1 configuration and file-based definitions to the native V2 format, preserving behavior and all unrelated settings.
- **Result:** Migrated. `opencode.json` and all 28 agent definitions are native V2 and validated; the configured plugin is confirmed V2-compatible and loaded at runtime.

---

## 1. Summary

| Item | V1 | V2 (after migration) |
|---|---|---|
| Provider block | `provider` (singular) | `providers` |
| Provider runtime package | `npm: "@ai-sdk/openai-compatible"` | `package: "aisdk:@ai-sdk/openai-compatible"` |
| Provider request options | `options: { baseURL, headerTimeout, chunkTimeout }` | `settings: { baseURL, headerTimeout, chunkTimeout }` |
| Model tool / modality flags | `tools`, `modalities`, `attachment` | `capabilities.tools`, `capabilities.input`, `capabilities.output` |
| Plugin list | `plugin` (singular) | `plugins` |
| Agent variant | `variant: "think"` (separate field) | folded into `model: "...#think"` |
| Agent permissions | `permission: { ... }` (object, grouped by tool) | `permissions: [ { action, resource, effect } ]` (ordered array) |
| Permission action names | `bash`, `task`, `write`/`patch` | `shell`, `subagent`, `edit` |

**Files changed:** `opencode.json` + 28 agent `.md` files in `agents/`.

---

## 2. `opencode.json` changes

- `provider` → `providers`; the `ollama` provider kept its ID, models, and endpoint.
- `npm` → `package`, with the `aisdk:` prefix added (AI SDK package): `@ai-sdk/openai-compatible` → `aisdk:@ai-sdk/openai-compatible`.
- `options` → `settings` (`baseURL`, `headerTimeout: false`, `chunkTimeout: false` preserved).
- Each model's `tools: true` + `modalities: { input, output }` → `capabilities: { tools, input, output }`.
- Each model's V1-only `attachment: true` was **dropped** (no V2 equivalent; image input is already expressed by `capabilities.input: ["text","image"]`).
- `plugin` → `plugins` (value unchanged: `["@upstash/context7-opencode"]`).
- `default_agent: "plan"` kept (valid V2).
- `agents.research-director`: `variant: "think"` folded into `model: "ollama/qwen3.8:27b-mxfp8#think"`; the V1 `permission` object became the ordered `permissions` array (9 rules).

Models preserved (6): `qwen3.6:35b-a3b-mxfp8`, `qwen3.6:35b-a3b-coding-mxfp8`, `qwen3.8:27b-mxfp8`, `qwen3.8:27b-mtp-q8_0`, `qwen3.6:27b-coding-mxfp8 ` (note: trailing space in the key — pre-existing, see §6), `qwen3.8:27b-mlx` (display name `qwen3.8:27b-mlx-q4`).

---

## 3. Agent file changes (`agents/*.md`, 28 files)

Every V1 `permission:` object was converted to a V2 `permissions:` array of `{ action, resource, effect }` rules, preserving the original rule order (last match wins).

**Permission action renames applied in every file:**

| V1 action | V2 action |
|---|---|
| `bash` | `shell` |
| `task` | `subagent` |
| `write` / `patch` | `edit` |
| `read`, `webfetch`, `websearch`, `external_directory`, `question` | unchanged |

**Per-agent specifics:**

- 16 "standard" subagents (assumption-excavator, competitor, contrarian, counterfactual-generator, dreamer, empiricist, ethicist, gap-analyzer, heretic, historian, methodologist, paradox-sifter, pragmatist, skeptic, student, theorist): 7 rules each.
- `code-reviewer`: 10 rules (4 `shell` rules for `git diff/log/show`, `edit: deny`, `webfetch: deny`, `subagent: allow`).
- `debugger` (primary): 2 rules (`shell: ask`, `edit: allow`). V1 `edit: allow` + `write: allow` collapsed to a single `edit: allow` (identical, no behavior change).
- `literature-scout`: 8 rules (2 `shell` rules for the `academica search` allowlist).
- `style-auditor`: 9 rules (3 `shell` rules for `academica gate`/`voice`).
- `verifier`: 8 rules (2 `shell` rules for `academica *`).
- `writer`: 9 rules (3 `shell` rules for `academica gate`/`check`).
- `research-director` (primary): 14 rules, including the custom actions in §6.

**`docs-rewriter` special handling:**
- V1 `model: inherit` **dropped** — a V2 subagent with no `model` inherits the parent's model by default, so behavior is preserved.
- V1 top-level `temperature: 0.3` **moved to `request.body.temperature`** — the V2 location for it (kept for fidelity; per the V2 docs it is "kept but not sent to the model" and has no runtime effect unless moved to a model variant).

**Preserved unchanged in frontmatter:** `mode`, `description`, `model`, `skills` — all valid V2 fields.

---

## 4. Intentionally left unchanged

| Item | Reason |
|---|---|
| `commands/*.md` (4: careful-review, finish-work, learn, session-summary) | Already V2-compatible: only `name` + `description` frontmatter; no `subtask`/`variant`/`model`/`permission`. |
| `skills/` (14 skill dirs) | Skill frontmatter and bodies need no V2 rewrite; `.opencode/skills/` discovery is unchanged. |
| `agent-config.json` | Uses a **different schema** (`oh-my-opencode` / `oh-my-openagent`), not OpenCode's. Migrating it would break that separate tool. Left untouched. |
| `service.json` | Contains a **secret** (service password). Not read, edited, or printed. |
| `AGENTS.md`, `package.json`, `package-lock.json`, `node_modules/` | Unrelated to the V1→V2 config conversion. |

---

## 5. Plugin compatibility check — `@upstash/context7-opencode`

**Verdict: V2-compatible and confirmed loaded.**

- **Latest version is `0.2.1`** (published 2026-10-13). Its `devDependencies` include **both** `@opencode/plugin` (V2, `^2.0.16`) and `@opencode-ai/plugin` (V1, `^1.18.33`) — the documented dual-export pattern.
- **Compiled entry point (`dist/index.js`) confirms V2 support:** a `v2Plugin` object with `id: "context7"` and `async setup(ctx)` using the V2 context API — `ctx.mcp.transform(...)`, `ctx.skill.transform(...)`, `ctx.options`.
- **Type declaration (`dist/index.d.ts`) is a dual export:** a V1 `server(PluginInput)` path and a V2 `setup(context: Plugin.Context)` path. The file's own comment states: *"OpenCode v2 calls `setup`; OpenCode v1 (1.18.29+) calls `server`."*
- **Runtime confirmation:** `opencode plugin list` on the running v2.2.7 service reports `context7  0.2.1  @upstash/context7-opencode`. The plugin is active.
- The config's `plugins: ["@upstash/context7-opencode"]` is the correct V2 form (matches the plugin's own V2 README).

**Caveat:** version `0.1.0` (2026-08-18) is **V1-only** (only `@opencode-ai/plugin`) and would **not** run in V2. The config does not pin a version, so npm resolves the latest (`0.2.1`, V2-compatible). If you want to be explicit, pin `@upstash/context7-opencode@^0.2.0`.

**What the plugin adds (at runtime):** a remote MCP server named `context7` (OAuth or `CONTEXT7_API_KEY`) and a skill named `context7-mcp`. Both are additive; an entry you configure yourself wins.

---

## 6. Judgment calls and open items (please review)

These preserve your behavior but deserve a conscious check, because V2 changed the model in ways that cannot be mapped one-to-one.

1. **`write` vs `edit` conflict in `opencode.json` `research-director`.** V1 had `write: "allow"` **and** `edit: "deny"`. V2 collapses `write`/`patch`/`edit` into one `edit` action, so only one effect can apply. **Resolved per your choice: `edit: allow`** (file creation is required by the pipeline; the "block editing existing files" restriction is dropped).
2. **`#think` variant.** `model: "ollama/qwen3.8:27b-mxfp8#think"` was kept from V1 `variant: "think"`, but **no `think` variant is defined** for that model. V2 errors on an unknown variant. If startup fails on this agent, either remove the `#think` suffix or add a `think` variant to the model in `providers.ollama.models`.
3. **Dual `research-director` definitions.** Both `opencode.json` (with `#think`) and `agents/research-director.md` (without `#think`) define the same agent. V2 merges them (permissions append; later scalar wins). This was pre-existing; flag if you want them reconciled.
4. **Non-standard fields on the JSON `research-director`.** `skills` and `fallback_models` are not documented V2 agent fields; they were preserved (likely consumed by the `oh-my-opencode` layer). V2 Core may ignore them.
5. **Custom permission actions** — `doom_loop`, `plan_enter`, `plan_exit`, `repo_clone`, `repo_overview`, `call_omo_agent` (in `research-director.md` and others) are **not V2 Core actions** (the docs explicitly note `doom_loop` is not a current Core action). They are preserved as-is and only take effect if a plugin defines them.
6. **Trailing-space model key** `qwen3.6:27b-coding-mxfp8 ` — a pre-existing typo, preserved exactly so no reference could change. No agent references it, so it is inert.
7. **`external_directory` default.** V1 asked before external paths; V2 allows them by default. Your explicit `external_directory: allow` rules are preserved, and the `* deny` rules in subagents still deny external access, so the effective behavior is unchanged for those agents.

---

## 7. Verification performed

- **`opencode.json`:** valid JSON (parsed with `node`); no V1 `provider`/`plugin` keys remain; `package` has the `aisdk:` prefix; `settings` holds `baseURL`/`headerTimeout`/`chunkTimeout`; `research-director` has a `permissions` array and a `#think` model ref.
- **All 28 agent files:** parsed as YAML with `pyyaml`; **0 malformed permission rules**; every rule has exactly `{ action, resource, effect }` with a valid effect; **0** leftover V1 markers (`permission:` singular, `variant:`, `model: inherit`, top-level `temperature:`).
- **Commands:** all 4 confirmed V2-compatible (only `name`/`description` frontmatter; no V1 markers).
- **Runtime:** `opencode --version` → v2.2.7; `opencode plugin list` → `context7 0.2.1` active.

**Not verified:** live model resolution of `#think` (would require running a session on that agent — see open item 2); whether the custom actions (`doom_loop` etc.) are actually registered by a plugin at runtime.

---

## 8. Backup

A copy of every changed file (original `opencode.json` + all 28 agent `.md` files) was taken **before** any edit:

```
/private/var/folders/h0/y9lck4c90jzgw8k3xs0h6zlc0000gn/T/opencode/v1-backup-20261114-220116
```

(Not a git repo, so this is the recovery point. Restore by copying the files back, then reload.)

---

## 9. Recommended next steps

1. Start a session on `research-director` and confirm `#think` does not throw a model-resolution error (open item 2). If it does, remove `#think` or define the variant.
2. Confirm the `context7` MCP server connects (first documentation lookup opens an OAuth browser window, or set `CONTEXT7_API_KEY`).
3. Decide on the dual `research-director` definitions (open item 3) if the merge produces an unexpected model.
4. Optionally pin the plugin: `@upstash/context7-opencode@^0.2.0`.
5. Delete the backup once you have validated V2 behavior for real work.
