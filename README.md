# deep-research skills — `lite` & `mini`

Two token-/quota-thrifty variants of Claude Code's built-in `deep-research`, packaged as
installable Agent Skills. Same multi-source, adversarially fact-checked research
pipeline — just cheaper to run. Each runs on **your own** usage/quota.

| Skill | What's different | Coverage | Best for |
|---|---|---|---|
| **deep-research-lite** | Mechanical agents (Search/Fetch/Verify) on Sonnet; Scope + Synthesis stay on the strong model | Full | "Same research, spare my limit" |
| **deep-research-mini** | lite **+** capped fan-out (top-10 sources, top-12 claims) | Slightly narrower | Fast / cheap runs |

Both keep the full **3-vote adversarial verification** per claim — the savings come from
the model tier and (for `mini`) breadth, not from checking less rigorously.

## Requirements
- **Claude Code** (desktop app, CLI, or IDE extension), recent version — the app that
  ships the built-in `deep-research` workflow. **Not** for claude.ai web chat alone.
- Access to the **Sonnet** model (standard).

## Install

### Option A — `npx skills add` (one command per skill)
```
npx skills add https://github.com/2t5796wj2d-dev/deep-research-skills/tree/main/deep-research-lite
npx skills add https://github.com/2t5796wj2d-dev/deep-research-skills/tree/main/deep-research-mini
```
Subfolder skills need the full GitHub **tree** URL (as above).

### Option B — clone & copy
```
git clone https://github.com/2t5796wj2d-dev/deep-research-skills.git
cp -R deep-research-skills/deep-research-lite deep-research-skills/deep-research-mini ~/.claude/skills/
```
Then restart Claude Code or open a new session.

## Use
Just ask Claude Code:
- "run **deep-research-lite** on <question>"
- "run **deep-research-mini** on <question>"

## How it works
Each skill's `SKILL.md` tells Claude to run the bundled workflow script
(`deep-research-*.js`) via the `Workflow` tool. Those scripts are byte-for-byte the
built-in `deep-research` pipeline, changed only by (a) `model: "sonnet"` on the mechanical
agents and (b) for `mini`, two constants (`MAX_FETCH`, `MAX_VERIFY_CLAIMS`).

## License
MIT — see [LICENSE](LICENSE).
