# Design: Sharded Module Configuration

> **Status**: Draft · **Scope**: All `@neottia/*` modules · **First consumer**: [`@neottia/memory-core`](https://github.com/dragoscirjan/neottia/issues/1) · **Lineage**: `harnessctl-v2/extensions/generic-tools` config system

## 1. Problem

Neottia modules must work in three very different deployment shapes:

1. **Standalone** — `@neottia/memory-core` used as a plain library by anyone, with no other Neottia code present
2. **In-process extension** — pi and OpenCode extensions running inside a user's project
3. **MCP server** — spawned as a child process by *any* harness (Claude Code, Codex, Copilot, Kiro, pi, OpenCode) through its `mcpServers` declaration

A single centralized config schema (harnessctl-v2's approach) breaks down here: every new module would force a change to a shared schema, and standalone consumers would carry config semantics they don't use.

## 2. Decision

**Configuration is split into module-owned shards, defined per module, aggregated only when a tool requires it.**

Each Neottia module:

1. **Owns a section of the shared config object** — the object keeps the harnessctl-v1 shape (`version`, `paths`, `workflow`, `mcp`, `mcpServers`, `skills.*`); a module's shard is one subtree of it
2. **Owns its shard's Zod schema** — including validation and error reporting for that section only; other sections are opaque
3. **Owns its env-var namespace** — every leaf value resolves through its own chain and has a default
4. **Can operate with zero config** — missing file, missing section, or empty environment must always produce working defaults

### 2.1 The two structural variables (per module)

A module needs exactly two settings to locate its configuration:

| Setting | Resolution chain | Purpose |
|---|---|---|
| **Config file location** | `NEOTTIA_CONFIG_FILE` → `<MODULE>_CONFIG_FILE` → `.neottia/config.yml` | Where to read config from. The module-specific fallback lets a standalone deployment point at its own file without claiming the global name |
| **Shard path** | `NEOTTIA_CONFIG_<MODULE>_PATH` → the module's section (e.g. `skills.memory`) | Dot-path into the config object where the module's shard lives |

### 2.2 Per-leaf resolution chain

Every config value inside a shard resolves the same way:

```text
explicit call argument  >  environment variable  >  file shard value  >  module default
```

Env-var naming convention (mechanical rule for all modules):

```text
NEOTTIA_<MODULE>_<SECTION>_<LEAF>   e.g. NEOTTIA_MEMORY_RETRIEVAL_LIMIT
```

Env strings are coerced to their schema types through the same Zod schema — there is one validation path, not two.

### 2.3 Credential rule

Secret-shaped values (database user/password, tokens) are **never literal in the config file**:

- The config value is either **absent** (→ module reads its default env var) or a **`${VAR}` reference** (→ expanded from the environment at config-load time; unset variable ⇒ `ConfigError` naming both the config path and the missing variable)
- Literal secrets are **rejected at schema validation** — a schema-level rule, not a heuristic
- The generic secret scanner (patterns + entropy) remains as a second, independent net

This standardizes the `{env:VAR}` convention already used in harnessctl-v2's `mcpServers` declarations.

### 2.4 Validation ownership — Zod everywhere

**All configuration is Zod-validated. No config value reaches runtime without passing a schema.**

- Every shard — module-owned **and** shared (e.g. `mcpServers`) — must have a Zod schema; a shard without an owning schema cannot be read
- The config root has a minimal root schema (`version` literal, known section keys) so structural drift fails fast
- Env values are coerced and validated through the **same** shard schemas — one validation path for `env`, `file`, and `overrides` sources
- The `${VAR}`-only credential rule (§2.3) is enforced **in the schema** (string pattern / refine), not by ad-hoc checks
- **Published JSON Schema contracts are generated from the Zod schemas** (harnessctl-v2's `generate-contracts.ts` pattern) — the `.schema.json` artifacts are build outputs, never hand-maintained, so contracts and code cannot drift
- Error reporting follows the harnessctl-v2 convention: Zod issues are formatted into precise dot-paths (deepest-union reduction) and carried on `ConfigError.validationPaths[]`

A module validating `loadConfig()` only **parses and validates its own shard**. The rest of the config object is root-schema-checked (YAML mapping, `version` present, section keys known) but never semantically interpreted.
- Consequence: modules can evolve independently; a config file containing only `version: 1` plus one shard is valid for a standalone deployment
- Cross-shard aggregation (future orchestrating tools) is **pull-based**: `aggregate(['memory', 'issues'])` — nothing reads the whole file unless asked, and unknown top-level keys are rejected at aggregation time

## 3. Worked example: `@neottia/memory-core`

### 3.1 Shard location

- File: `NEOTTIA_CONFIG_FILE` → `NEOTTIA_MEMORY_CONFIG_FILE` → `.neottia/config.yml`
- Shard path: `NEOTTIA_CONFIG_MEMORY_PATH` → `skills.memory`

### 3.2 Config fragment (final shape)

*(The fragment below is validated by `memoryConfigSchema` — see §2.4. `skills.memory` is described by that Zod schema: the single source of truth for the shard, the env-var typing, the `${VAR}` credential rule, and the generated published JSON Schema.)*

```yaml
# .neottia/config.yml — harnessctl-shaped object; only the memory shard shown
version: 1
skills:
  memory:
    enabled: true
    root: .neottia/memory
    backend: filesystem        # | postgres
    namespace:
      organization_id: local
      project_id: my-project
      default_topic: general
      scope: global            # optional third namespace key (branch/workspace id)
    provider:                  # backend: postgres only
      db:
        pg:
          host: db.internal.example     # literal OK
          port: 5432                    # literal OK
          database: neottia             # literal OK
          ssl: true                     # literal OK
          user: "${PG_USER}"            # ${VAR} reference ONLY
          password: "${PG_PASSWORD}"    # ${VAR} reference ONLY
    retrieval:
      limit: 8
      max_chars: 12000
      include_superseded: false
    cache:
      max_age_ms: 300000
      stale_policy: prompt       # prompt | rebuild | fail
    security:
      secret_patterns: []        # extra custom patterns
      entropy_heuristic: true
      limits:
        max_file_bytes: 16777216
        max_files: 10000
        max_total_bytes: 268435456
```

### 3.3 Full resolution table

| Config path | Env var | Default |
|---|---|---|
| *(file location)* | `NEOTTIA_CONFIG_FILE` → `NEOTTIA_MEMORY_CONFIG_FILE` | `.neottia/config.yml` |
| *(shard path)* | `NEOTTIA_CONFIG_MEMORY_PATH` | `skills.memory` |
| `memory.enabled` | `NEOTTIA_MEMORY_ENABLED` | `false` |
| `memory.root` | `NEOTTIA_MEMORY_ROOT` | `.neottia/memory` |
| `memory.backend` | `NEOTTIA_MEMORY_BACKEND` | `filesystem` |
| `memory.namespace.organization_id` | `NEOTTIA_MEMORY_NAMESPACE_ORGANIZATION_ID` | `local` |
| `memory.namespace.project_id` | `NEOTTIA_MEMORY_NAMESPACE_PROJECT_ID` | `project` |
| `memory.namespace.default_topic` | `NEOTTIA_MEMORY_NAMESPACE_DEFAULT_TOPIC` | `general` |
| `memory.namespace.scope` | `NEOTTIA_MEMORY_NAMESPACE_SCOPE` | `global` |
| `memory.db.pg.host` | `NEOTTIA_MEMORY_DB_PG_HOST` | `localhost` |
| `memory.db.pg.port` | `NEOTTIA_MEMORY_DB_PG_PORT` | `5432` |
| `memory.db.pg.database` | `NEOTTIA_MEMORY_DB_PG_DATABASE` | `neottia` |
| `memory.db.pg.ssl` | `NEOTTIA_MEMORY_DB_PG_SSL` | `true` |
| `memory.db.pg.user` | *(must be absent or `${VAR}`)* | `NEOTTIA_MEMORY_DB_PG_USER` |
| `memory.db.pg.password` | *(must be absent or `${VAR}`)* | `NEOTTIA_MEMORY_DB_PG_PASSWORD` |
| `memory.retrieval.limit` | `NEOTTIA_MEMORY_RETRIEVAL_LIMIT` | `8` |
| `memory.retrieval.max_chars` | `NEOTTIA_MEMORY_RETRIEVAL_MAX_CHARS` | `12000` |
| `memory.retrieval.include_superseded` | `NEOTTIA_MEMORY_RETRIEVAL_INCLUDE_SUPERSEDED` | `false` |
| `memory.cache.max_age_ms` | `NEOTTIA_MEMORY_CACHE_MAX_AGE_MS` | `300000` |
| `memory.cache.stale_policy` | `NEOTTIA_MEMORY_CACHE_STALE_POLICY` | `prompt` |
| `memory.security.entropy_heuristic` | `NEOTTIA_MEMORY_SECURITY_ENTROPY_HEURISTIC` | `true` |

### 3.4 Resolution algorithm

```text
loadMemoryConfig(cwd, overrides?)
  1. locate file:      NEOTTIA_CONFIG_FILE ?? NEOTTIA_MEMORY_CONFIG_FILE ?? .neottia/config.yml
  2. missing file?     → shard = {}                     (standalone/naked mode)
  3. read + YAML parse → navigate to shard path
                        (NEOTTIA_CONFIG_MEMORY_PATH ?? skills.memory)
  4. missing shard?    → shard = {}                     (file exists, memory unconfigured)
  5. overlay:          file shard ← env vars (Zod-typed coercion)
  6. defaults:         fill the rest
  7. validate:         memory shard schema ONLY
  8. return            resolved MemoryConfig
```

### 3.5 How each consumption surface uses it

| Surface | Launch model | Dominant channel | Wrapper responsibility |
|---|---|---|---|
| pi extension | in-process | file shard + env | none — calls `loadMemoryConfig({ cwd })`; passes `interactive: true` so `stale_policy: prompt` can ask the user |
| OpenCode extension | in-process | file shard + env | same as pi; may bridge plugin options → overrides, but owns no config itself |
| MCP server | child process | **env vars** — the harness's `mcpServers.env` block maps 1:1 onto the leaf env vars | stdio transport + tool registry only; zero config schema of its own |
| standalone library | imported | explicit `overrides` argument / defaults | nothing |

Because the MCP launch site *is* a config transport, every harness Neottia does not write an extension for is still fully configurable:

```yaml
# Claude Code / Codex / Copilot / Kiro — no Neottia code needed
mcpServers:
  memory:
    command: npx
    args: ["-y", "@neottia/memory-mcp"]
    env:
      NEOTTIA_MEMORY_BACKEND: postgres
      NEOTTIA_MEMORY_DB_PG_HOST: db.internal.example
      NEOTTIA_MEMORY_NAMESPACE_PROJECT: my-project
      PG_USER: deploy
      PG_PASSWORD: "${PG_PASSWORD}"
```

`mcpServers` remains a **shared, deployment-level shard** (owned by the deployment, not by any module), exactly as in harnessctl-v2 — including per-host (`opencode:` / `pi:`) overrides.

## 4. Consequences

**Positive**

- Adding a module adds config without touching a central schema
- Standalone operation by construction — a module cannot require the host
- MCP-only harnesses get full configurability with zero integration code
- One validation path per shard (Zod), typed env coercion included
- No secrets in config files, enforceable by schema

**Negative / tolerated**

- Env-var surface grows linearly with config leaves (mitigated: only leaves worth overriding get env vars; file shard covers the rest)
- Two modules sharing a concern (e.g. storage roots) must agree by convention, not by schema
- No global config versioning per shard initially — `version: 1` covers the whole object; shard-level migrations are a module's own concern (memory carries the harnessctl `version: 1 → rewrite` behavior forward)
- Every module takes a `zod` dependency for its shard schema (small, pure, ubiquitous in the TS ecosystem)

**Future**

- `@neottia/config-kit`: a small shared helper (file discovery, shard navigation, env mapping, `${VAR}` expansion, merge) consumed by every module — extracted from memory-core's implementation, not designed up-front

## 5. References

- Issue: [neottia#1 — @neottia/memory-core](https://github.com/dragoscirjan/neottia/issues/1)
- Reference implementation: `harnessctl-v2/extensions/generic-tools` (`config.ts`, `contracts/config-v1.schema.json`, `config-v1.defaults.json`)
- Reference memory implementation: `harnessctl-v2/extensions/generic-tools/memory.ts`
