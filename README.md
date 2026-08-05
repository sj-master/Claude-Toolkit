# Claude Toolkit

**Stop prompting. Start engineering with AI.**

Prompt frameworks, workflow systems, and templates for using Claude on real
work — built and used in production, not collected from the internet.

Built by **PHX Academy**.

---

## What is here today

| | |
|---|---|
| [`frameworks/`](frameworks/) | The COCDR framework — Context, Objective, Constraints, Deliverables, Review |
| [`prompts/`](prompts/) | Working prompts, organised by task |
| [`workflows/`](workflows/) | End-to-end processes: build, debug, document, ship |

<!--
  Everything listed above must exist before this README is pushed.
  A README that promises folders which are not there is the fastest way to
  lose a reader — they click, get a 404, and do not come back.
-->

## Planned

Not built yet, listed so you know the direction:

- `templates/` — READMEs, ADRs, runbooks, SOPs
- `cheatsheets/` — quick references
- `courses/` — structured learning paths
- `examples/` — annotated real projects

---

## Why this exists

Most "prompt packs" hand you text to paste. Paste it at a different problem and
it stops working, because you were given an output rather than a method.

This teaches a repeatable structure you can apply to anything:

```
CONTEXT      what the model needs to know
OBJECTIVE    what "done" looks like
CONSTRAINTS  what it must not do
DELIVERABLES the exact artifacts you want back
REVIEW       how you will judge the result
```

Most bad AI output is a missing CONSTRAINT or an unstated REVIEW criterion —
not a missing magic word.

---

## Quick start

1. Open [`frameworks/COCDR.md`](frameworks/COCDR.md) — ten minutes, and it
   changes how you write every prompt after it.
2. Take a prompt from [`prompts/`](prompts/) and adapt it to your project.
3. Read a workflow in [`workflows/`](workflows/) for a full worked process.

---

## Related

- **[repo-release-kit](https://github.com/sj-master/repo-release-kit)** —
  audit, document, version and release any repository properly.
- **[phx-project-template](https://github.com/sj-master/phx-project-template)** —
  one-command scaffolder and repo standard.

---

## Contributing

Prompts, workflows and fixes welcome. If you submit a prompt, say what you used
it for and what it produced — an untested prompt is a guess.

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, adapt it. Attribution welcome.

---

© 2026 Skyler J. Jones · PHX Academy
