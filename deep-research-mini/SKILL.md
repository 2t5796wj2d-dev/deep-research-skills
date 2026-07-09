---
name: deep-research-mini
description: Maximally token-thrifty deep research — same pipeline and full 3-vote verification as the built-in deep-research, but with model tiering (search, fetch and verify agents on Sonnet) plus a capped fan-out that keeps only the top 10 sources and top 12 claims instead of 15 and 25. Cheapest of the deep-research variants, with somewhat narrower coverage. Use for fast, cheap research where the top sources suffice; if breadth or exhaustiveness matters, prefer deep-research-lite or the built-in deep-research.
---

# deep-research-mini

The most token-thrifty variant of the built-in `deep-research`. Same 5-phase pipeline
(Scope → Search → Fetch → Verify → Synthesize) and same adversarial **3-vote**
verification per claim. Two changes vs. the original:

1. **Model tiering** — Search, Fetch and Verify agents run on **Sonnet** (Scope and
   Synthesis stay on the session model).
2. **Capped fan-out** — `MAX_FETCH` 15 → **10** sources and `MAX_VERIFY_CLAIMS` 25 →
   **12** claims. Fewer agents (~53 vs ~97), lower raw token count.

The verification depth per claim is unchanged — only the **breadth** is trimmed. So the
report is checked just as rigorously; it simply draws on somewhat fewer sources.

## When to use
Fast, cheap research where the top ~10 sources suffice. If the topic is broad with many
relevant sources, prefer `deep-research-lite` (full breadth) or the built-in
`deep-research`. If the question is underspecified, ask 2–3 clarifying questions first.

## How to run
Run the **bundled workflow** with the `Workflow` tool:

```
Workflow({
  scriptPath: "<absolute path to deep-research-mini.js in THIS skill's own directory>",
  args: "<the clarified research question as a plain string>"
})
```

- `deep-research-mini.js` sits right next to this SKILL.md — resolve its absolute path
  from this skill's own directory.
- Pass the research question as `args` (a plain string).
- Present the returned report: summary, findings (confidence + sources), caveats, open
  questions.

Self-contained: only workflow-harness globals (`agent`, `pipeline`, `parallel`, `phase`,
`log`, `args`) plus `WebSearch`/`WebFetch`. No dependencies, no API keys.

## Fallback
If your Claude Code cannot run a workflow by `scriptPath`, copy `deep-research-mini.js`
into `~/.claude/workflows/` and run it by name instead:
`Workflow({ name: "deep-research-mini", args: "<question>" })`
