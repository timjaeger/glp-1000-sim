---
name: grip-shot
description: Turn a scene, character, place or object from the film Grip into Higgsfield image or video generations that stay faithful to the merged GLP-1000 world. Runs the /world check first, then builds prompts whose every visual detail traces to canon or is marked invented, keeps one look across shots with reusable Elements, and quotes the cost before spending credits. Use for any Grip storyboard frame, character sheet, location plate or test clip.
---
# /grip-shot: a canon-faithful Higgsfield shot

The request is the user's message after `/grip-shot`: a beat from
`film/grip.md` or `film/grip-day.md`, a character, a place or an object.

## Step 1: know what the world says

Run the `/world` skill's oracle pass on the request first, against
`merged/L4.md`, `film/grip.md`, `film/grip-day.md` and `bible/grip/`. Keep
its three lists in view while prompting: what is canon, what is derived,
what the canon is silent on. If an accepted bible entry already covers the
subject, use it and do not re-derive.

## Step 2: the look of Grip

Every shot shares one look. Read `film/grip-look.md` and follow it; its
last section gives the line to append to every prompt. If the file is
missing from the Project, stop and ask for it rather than choosing a look
per shot, because shots with different looks will not cut together.

Whatever the look, these are fixed by the world:

- 2036 looks almost exactly like the present at street level. No flying
  cars, no neon, no chrome. The strangeness is in bodies, pharmacies,
  clinics and warehouse floors.
- Bodies carry class. The suited roster workers at the hub are soft-armed
  and narrow at the shoulder inside soft grey exoskeletons. Trey is broad,
  callused, unsuited. Dana crosses from one to the other in the one day the
  film covers. Loretta is 84, thin, with the forward stoop of a long-term user.
- The hub floor is run by humanoid robots that never slow, never look, and
  route around people. They are indifference, not menace.
- Props that exist: the pharmacy kiosk with a badge scanner and a green,
  amber or red screen; the dynamometer and the chair for the five chair
  stands; the printed sheet of gym slots; the logging pill cap that blinks
  when opened; a daily pill bottle; weekly pens; restart packs on a pharmacy
  shelf next to condoms; protein bowls priced by the gram; a weekend
  "holiday menu"; the breakroom screen with the steadiness column; the
  exoskeleton rack.
- Setting: Groveport, Ohio, one day, the December 2036 checkpoint day. A
  cross-dock at Rickenbacker. Alum Creek Drive. A clinic. A kitchen table.

## Step 3: build the prompt

Write the generation prompt as plain visual description: subject, action,
setting, light, lens, framing, mood. Then, under it, a provenance block the
user sees but the model does not, one line per visual element:
`element: [canon: section] | [derived] | [invented]`. Anything `[invented]`
must contradict nothing and add no policy, drug, statistic or dated event.

Rules:
- No readable text in frame that states a figure, a price, a law or a brand
  the world does not name. Screens show colours and bars, not numbers,
  unless the beat needs a number the canon gives (183.4 on the kiosk is
  canon; invent no others).
- No real-world brand names or logos in the prompt. The world names
  products; the image does not need to.
- No gore. The world's harm is quiet: a fall, a bruise, a hand that cannot
  close.
- Faces of the five named characters must stay consistent. See step 4.

## Step 4: Elements, so faces and places hold

Before the first character shot, search the user's Higgsfield Elements
(`elements_search`) for Dana, Loretta, Eli, Marisol, Trey, the hub floor
and the clinic trailer. Reuse any that exist by embedding
`<<<element_id>>>` in the prompt. If none exists, generate a clean
reference frame first (neutral light, three-quarter view), confirm it with
the user, then create the Element with `elements_create` (category
`character` or `environment`, display name the character's name) and reuse
it in every later shot. Never create an Element the user has not approved;
never invent a handle.

## Step 5: model, cost, generate

- Pick the model from `models_explore` with action `list` and the output
  type. Take the first model of that type unless another entry's `purpose`
  fits, and keep the same model for the whole series.
- Quote first: `estimate_image_cost` or `estimate_video_cost` with the full
  params. Show the user the cost. Generate only when they say so, with
  `params: {"ref": "<quote_ref>"}` so the quoted request runs exactly.
- Use `count` 2 to 4 only for variants of one prompt. For several different
  shots use the batch tools, then `jobs_wait` (timeout 15 seconds or less,
  repeated) and one `show_generation_by_ids`.
- If the server returns `unlim_choice`, put the question to the user and
  repeat the call with their answer. Never set `use_free_gens` unless asked.
- Preserve references and seed between a shot and its revisions.

## Step 6: hand back

For each shot give: the prompt, the provenance block, the model, the cost,
and the job id. Offer `/world` on anything the shot revealed the canon is
silent on, so the gap can be ruled rather than left to the next prompt.
