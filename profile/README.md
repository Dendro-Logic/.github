<p align="left">
  <a href="https://dendro-logic.com">
    <img src="https://raw.githubusercontent.com/Dendro-Logic/.github/main/assets/logo.png" alt="Dendro Logic" width="72" height="72" />
  </a>
</p>

# Dendro Logic

**Independent software studio and engineering consultancy, founded by Mike McGreal.**

We build real software products from first idea to live users, work alongside engineering teams as hands-on technical leaders, and publish the open-source AI delivery rules, checks, and skills we run on our own work every day.

## Open-source flagship: [Dendro-Logic/agentic-delivery](https://github.com/Dendro-Logic/agentic-delivery)

Everything we use to keep coding agents accurate across greenfield products and 70+ repo client estates, packaged in three adoption levels:

| Level | Adopt in | What you get |
|---|---|---|
| **Level 1: Repo hygiene & gates** | 1 hour | Shared rules for Claude Code and Cursor (`.md` + `.mdc`), boring-code examples, parser-backed `comment-gate.mjs`, `diff-budget.mjs`, `prove-red.mjs`, and a drop-in GitHub Actions workflow |
| **Level 2: Gated build & hardening** | 1 day | Four tested skills (`refine-unit`, `do-it-right`, `shakedown`, `vetted-doc`) with trigger evals, Claude Code plugin marketplace support, and `install.py` |
| **Level 3: Parallel scale & memory** | Team / multi-agent scale | Conflict-free per-unit build ledger and capabilities index, CI layout guard, fail-open Stop hook, and the Team Brain / Drawing Office / Yard architecture blueprint |

### Install in Claude Code

```text
/plugin install agentic-delivery --marketplace Dendro-Logic/agentic-delivery
```

*(Earlier Claude Code versions: `/plugin marketplace add Dendro-Logic/agentic-delivery` then `/plugin install agentic-delivery@dendro-logic`.)*

### Bootstrap any repository

```bash
git clone https://github.com/Dendro-Logic/agentic-delivery.git
cd agentic-delivery
python install.py init --repo /path/to/your-repo --level 1 --with-ci
```

## Links

- **Website:** [dendro-logic.com](https://dendro-logic.com/)
- **Interactive methodology walkthrough:** [dendro-logic.com/methodology](https://dendro-logic.com/methodology/)
- **Engineering write-ups & benchmarks:** [dendro-logic.com/engineering](https://dendro-logic.com/engineering/)
- **Dendro Labs:** [dendro-logic.com/labs](https://dendro-logic.com/labs/)
- **LinkedIn:** [linkedin.com/company/dendro-logic](https://www.linkedin.com/company/dendro-logic/)
- **Contact:** [hello@dendro-logic.com](mailto:hello@dendro-logic.com)