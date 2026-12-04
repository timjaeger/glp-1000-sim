---
name: world
description: Describe a person, place, thing or scenario in the merged GLP-1000 world, faithful to merged/L4.md.
disable-model-invocation: true
---
Request: $ARGUMENTS

If merged/L4.md does not exist, stop and tell me to run /merge-world first.

1. Give the request to the world-oracle subagent. Pass only the request, not
   this conversation.
2. Give its entry to the continuity-judge subagent, to check against
   merged/L4.md, film/grip.md and bible/grip/.
3. Show me the entry and the judge's findings. Fix nothing yourself.
4. Only when I say "accept", save the entry to
   bible/grip/<people|places|things|scenes>/<slug>.md with the tags left in,
   and commit it.
