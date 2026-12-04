# grip-world plugin

Two skills and two agents for working inside the merged GLP-1000 world of
the film **Grip**, in claude.ai chat, Cowork or Claude Code.

| Skill | What it does |
|---|---|
| `/world <question>` | Oracle pass (every fact tagged `[canon]`, `[derived]` or `[invented]`), then a continuity-judge pass, then "accept" / "fix" / your changes. Nothing is saved until you say accept. |
| `/grip-shot <beat, character, place or object>` | Runs the oracle on the subject, then writes Higgsfield prompts whose every visual detail traces to canon, reuses Elements so faces hold across shots, and quotes the credit cost before generating. |

| Agent | Where it runs |
|---|---|
| `world-oracle` | Cowork and Claude Code. In chat the `/world` skill does the pass itself. |
| `continuity-judge` | Same. |

The plugin carries no world files. The canon stays in this repository:

- `merged/L4.md` (canon, outranks everything)
- `film/grip.md`, `film/grip-day.md` (story facts)
- `bible/grip/` (accepted `/world` entries)
- `film/grip-look.md` (the shared visual style `/grip-shot` applies)

## Install in claude.ai chat

1. Zip the plugin so the manifest sits at `grip-world/.claude-plugin/plugin.json`
   inside the archive:

   ```bash
   cd plugin && zip -r grip-world.zip grip-world
   ```

2. Go to claude.ai > Customize > Plugins and upload `grip-world.zip`.
3. Make a Project for the film and add the five paths above to its
   knowledge (or add the GitHub repository with "+" > Add from GitHub).
   Without them `/world` stops and asks for the files, by design.
4. Enable the Higgsfield connector in the Project if you want `/grip-shot`
   to generate. The plugin names the Higgsfield tools; it does not carry an
   account.

Skills installed in chat sync to Claude Code and Cowork when you are signed
in with the same account. There the agents also run and `/world` writes the
accepted entry to `bible/grip/` and commits it.

## Install in Claude Code only

From the repository root:

```bash
claude plugin validate ./plugin/grip-world
```

then install it from this repository, which doubles as a marketplace
(`plugin/.claude-plugin/marketplace.json`):

```bash
/plugin marketplace add timjaeger/glp-1000-sim
```

```bash
/plugin install grip-world --marketplace timjaeger/glp-1000-sim
```

The repository's
own `.claude/skills` and `.claude/agents` already provide the same `/world`
in this checkout, so the plugin is for use outside it.

## Rules the skills enforce

- `merged/L4.md` outranks everything. `report/L*.md` is never opened.
- No knowledge from after November 2026.
- Invented detail may not add a policy, drug, statistic or dated event.
- Shots show no real brand, no readable invented figure, no gore.
- Credits are quoted and confirmed before any generation.
