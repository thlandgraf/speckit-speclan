# @speclan/speckit-speclan

Spec-kit extension that replaces spec-kit's default flat spec storage with SPECLAN's hierarchical entity model (Goal / Feature / Requirement / ChangeRequest).

## Architecture

Pure shell extension — no TypeScript, no Node.js runtime. All logic lives in `.sh` + `.ps1` script pairs consuming `data/format-spec.json` (generated from `libs/md-storage` Zod schemas).

```
speckit-speclan/
├── extension.yml           Spec-kit extension manifest
├── config-template.yml     Default configuration
├── commands/               Agent-facing command markdown (8 commands)
├── hooks/                  Core command hooks (after_specify, after_clarify, before_implement)
├── scripts/                Shell logic (.sh + .ps1 pairs)
├── templates/              Entity file templates (Mustache-style)
├── tests/                  Bats (POSIX) + Pester (Windows) test suites
└── data/
    └── format-spec.json    Single source of truth for format contract (generated)
```

## Key Constraints

1. **No monorepo imports at runtime** — subtree-pushed to `thlandgraf/speckit-speclan`; must be standalone
2. **Pure shell** — bash + yq + jq + git only; no Python, no Node
3. **Format parity** — must match the SPECLAN format contract in `.claude/rules/speclan.md` exactly
4. **Cross-platform** — every script ships as `.sh` + `.ps1` pair

## Nx Targets

```bash
npx nx build @speclan/speckit-speclan       # Generate format-spec.json
npx nx test @speclan/speckit-speclan        # Run Bats test suite
npx nx release-public @speclan/speckit-speclan  # git subtree push to public repo
npx nx pull-public @speclan/speckit-speclan     # git subtree pull from public repo
```

## Distribution

- Source: `apps/speckit-speclan/` in this monorepo
- Public mirror: `thlandgraf/speckit-speclan` (Apache-2.0)
- Install: `specify extension add speclan`
- Sync: `git subtree push/pull`

## Dependencies

| Dependency | Type | Purpose |
|------------|------|---------|
| `libs/md-storage` | Build-time only | Emits `format-spec.json` |
| bash >= 4 | Runtime | Script execution |
| yq >= 4 | Runtime | YAML frontmatter read/write |
| jq >= 1.6 | Runtime | JSON helpers, format-spec consumption |
| git >= 2.30 | Runtime | Owner detection, subtree operations |

## Status

Scaffold. Commands, scripts, templates, and tests are not yet implemented.
