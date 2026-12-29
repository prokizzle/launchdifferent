# LaunchDifferent (archived)

LaunchDifferent was planned as a "Product Differentiator": a SaaS that keeps a solo developer's product distinctive while they build it, so it launches profitable rather than commoditized. It never got past planning and a first package. Its two working parts now live elsewhere:

| What | Now |
|---|---|
| The product idea: vision, market scan, viability score, pivot proposals, launch gate | The [`launch-different`](https://github.com/prokizzle/claude-code-plugins/tree/main/plugins/launch-different) plugin in [prokizzle/claude-code-plugins](https://github.com/prokizzle/claude-code-plugins), as agent skills |
| `packages/observer` and `packages/observer-mcp` (Next.js dev errors for coding agents) | [prokizzle/next-dev-errors](https://github.com/prokizzle/next-dev-errors) |

```text
/plugin marketplace add prokizzle/claude-code-plugins
/plugin install launch-different@prokizzle-skills
```

## What is still here

- [`docs/planning/`](docs/planning/README.md): the 12-document strategy corpus (positioning, ICP, competitive landscape, decision log, risks, metrics, architecture bets, auto-pivot spec). The plugin's skills are built from `10-auto-pivot.md`.
- [`concept.md`](concept.md): the original game plan from May 2026.
- `packages/`: the observer code as it was before extraction.

The SaaS, the local daemon and the jj-based workflow in the planning docs were not built. This repository is read-only.
