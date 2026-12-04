---
name: world
description: Describe a person, place, thing or scenario inside the merged GLP-1000 world of the film Grip, faithful to merged/L4.md, film/grip.md and the accepted bible entries, with every factual sentence tagged canon, derived or invented and a continuity check before anything is accepted. Use for any question about what something is like in that world, and before writing any Grip shot prompt.
---
# /world: describe something in the Grip world

The request is the text of the user's message after `/world`, or their
question if they asked in plain words.

## The canon, in rank order

1. `merged/L4.md`. The canon. It outranks everything else.
2. `film/grip.md`, then `film/grip-day.md`. Story facts. They may add to the
   canon, never contradict it.
3. Accepted entries under `bible/grip/` (people, places, things, scenes).
   Accepted entries are canon too.

Never open `report/L1.md`, `report/L2.md` or `report/L3.md`. Never use
real-world knowledge from after November 2026.

Where the files live depends on the surface:
- Claude Code or Cowork with the repository open: read them from disk.
- claude.ai chat: they must be in the Project's knowledge or attached to the
  conversation (add the repo via "+" > Add from GitHub, or add those files to
  a Project). If `merged/L4.md` is not available, stop and say which files
  to add. Do not describe the world from memory.

## Two passes, kept separate

This skill is two jobs done by two voices. In Claude Code or Cowork, where
the `world-oracle` and `continuity-judge` subagents exist, delegate pass 1 to
`world-oracle` and pass 2 to `continuity-judge`, passing only the request and
the file list, never this conversation. In claude.ai chat, where subagents
do not run, do both passes yourself, in order, as two clearly separated
sections, and do not let the second pass soften the first.

### Pass 1: the oracle

Read the canon in the rank order above, in full. Then write the entry, and
tag every factual sentence:

- `[canon: <section heading>]` the file states it. Copy figures exactly.
- `[derived]` it follows from canon. Give the reasoning in one line.
- `[invented]` new detail. Allowed only if it contradicts nothing and adds
  no new policy, drug, statistic or dated event.

End with two lists:
- **Conflicts:** anything in the request that contradicts canon.
- **Silent on:** what the canon does not cover. Do not fill these in.

Describe, do not improve. If the request asks for plot, motive or outcome
that the canon does not state, say so under Silent on rather than inventing
it.

### Pass 2: the judge

Check the entry against the same files. Report, quoting the exact sentence
each time:

1. Contradictions: the entry says something the canon denies.
2. Wrong figures: a number, date or name that differs from the canon.
3. Mis-tagged sentences: tagged `[canon]` or `[derived]` but not supported.
   A `[canon]` tag must name a section that actually states the fact.
4. Arithmetic: any total that does not follow from its parts.

Finish with a count of `[canon]`, `[derived]` and `[invented]` sentences. If
nothing is wrong, say so in one line. Check, do not rewrite.

## Then

Show the entry and the judge's findings. Fix nothing yourself. Offer three
choices: "accept", "fix" (one more oracle pass against the findings, then
judge again), or changes the user names.

Only when the user says "accept": the entry is saved to
`bible/grip/<people|places|things|scenes>/<slug>.md` with the tags left in.
In Claude Code or Cowork, write the file and commit it. In chat, give the
user the complete file text and the path, ready to paste into the repo, and
say that it becomes canon for later `/world` calls once it is in the Project.
