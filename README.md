# Zero to Final

An [agent skill](SKILL.md) that keeps docs, specs, and comments concise and aligned with the current implementation.

Suppose CSV existed only in a draft.

~~Exports no longer support CSV.~~ → **Download reports as XLSX files.**

## Install

Requires [Node.js 22.20+](https://github.com/vercel-labs/skills#quick-start).

```sh
npx skills add micromagicman/zero-to-final
```

To target a [specific agent](https://github.com/vercel-labs/skills/blob/main/docs/agents.md), append `-a <agent-id>`.
For manual installation, copy [SKILL.md](SKILL.md) into `zero-to-final/` under your agent’s skills directory.

## Example prompt

> Use zero-to-final to align the export spec and comments with the current code.

## Short rule for agents without skill support

> Describe the current implementation as if it were the first design. Remove stale claims, discarded options, and repetition. Preserve real constraints.
