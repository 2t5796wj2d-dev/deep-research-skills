---
name: deep-research-lite
description: Token-lean deep research — same multi-source, adversarially fact-checked pipeline as the built-in deep-research (Scope, Search, Fetch, Verify, Synthesize, with full 3-vote verification), but the mechanical search/fetch/verify agents run on Sonnet instead of Opus, so coverage and rigor stay the same at much lower quota cost. Use when the user wants a deep, cited research report and wants to save tokens or quota. For maximum savings with slightly narrower coverage use deep-research-mini; if breadth matters most use the built-in deep-research.
---

# deep-research-lite

A token-lean variant of the built-in `deep-research`. Identical 5-phase pipeline
(Scope → Search → Fetch → Verify → Synthesize) and identical adversarial 3-vote
verification. The **only** change is **model tiering**: the ~95 mechanical agents
(Search, Fetch, Verify) run on **Sonnet**, while **Scope** and **Synthesis** stay on
the session model. Same breadth, much lower quota draw (roughly −75 % cost weight;
raw token count stays about the same).

## When to use
The user wants a deep, multi-source, fact-checked research report but wants to spare
their usage limit. If the question is underspecified (e.g. missing budget, use-case or
region), ask 2–3 clarifying questions first, then weave the answers into the question.

## How to run
Run the **bundled workflow** with the `Workflow` tool:

```
Workflow({
  scriptPath: "<absolute path to deep-research-lite.js in THIS skill's own directory>",
  args: "<the clarified research question as a plain string>"
})
```

- `deep-research-lite.js` sits right next to this SKILL.md — resolve its absolute path
  from this skill's own directory.
- Pass the research question as `args` (a plain string).
- When the workflow returns, present the report: executive summary, findings (each with
  confidence + sources), caveats, and open questions.

The script is self-contained: it uses only the workflow-harness globals (`agent`,
`pipeline`, `parallel`, `phase`, `log`, `args`) plus `WebSearch`/`WebFetch`. No
dependencies, no API keys.

## Fallback
If your Claude Code cannot run a workflow by `scriptPath`, copy `deep-research-lite.js`
into `~/.claude/workflows/` and run it by name instead:
`Workflow({ name: "deep-research-lite", args: "<question>" })`
