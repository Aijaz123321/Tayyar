# Tayyar — Content Guide and Verification Protocol

This game gives safety guidance. Nothing in `data/` is publishable until it
has been verified against official sources and reviewed by a qualified expert.
This guide is the protocol for that verification, per Part D (§48–49) of
`docs/BUILD_PLAN.md`.

## Non-negotiable rules

1. **Calm, hopeful tone.** No fear imagery, no gore, no jokes about victims or
   suffering. Light moments come only from family warmth. Success is framed as
   "you and your family are safe" and "you have a plan — keep it updated",
   never as a guarantee of real-life safety.
2. **No invented numbers.** No phone numbers, depths, distances, times or
   quantities unless verified against an official source. The Family Emergency
   Card leaves blanks for local emergency numbers. Go-bag weight/space values
   are abstract game units and are labelled as such.
3. **Every item is dated and sourced.** Each hazard, learn card, myth, alert,
   go-bag item, hazard-hunt item and glossary term carries
   `verifiedOn: "2026-12-20"` and `sources` naming official-type sources with
   "— verify before launch". Update `verifiedOn` only after a real check.
4. **Two independent sources per instruction** — one official (national or
   provincial disaster management authority, meteorological department,
   national Red Crescent society, recognized rescue/fire service) and one
   established international source (IFRC/Red Cross, WHO, recognized
   civil-protection agency) where applicable.
5. **Region-dependent guidance is marked.** Learn cards carry
   `regionDependent: true` where advice varies by area or building type
   (e.g. river vs urban flooding, mud-brick vs reinforced buildings, local
   evacuation routes and shelter locations). The game must show "depends on
   your area — follow your local authorities" for these.
6. **Medical content is basic only.** First aid at a widely accepted level,
   always with "seek medical help". No dosage advice. The inhaler is always
   "use as prescribed by your doctor". Heat stroke, hypothermia and breathing
   trouble are always "seek medical help immediately".
7. **No official impersonation.** Alerts in `data/alerts.json` are fictional
   teaching examples with generic design, no real agency branding, logos or
   uniforms. The disclaimer — "Educational guide. Follow official warnings
   and instructions from authorities in your area." — appears on the landing
   page, start screen, exports and footer.
8. **Privacy.** The game never asks for real addresses, phone numbers or ID
   numbers. Family Card data stays on the user's device.
9. **Kind myth correction.** Explain why a myth is wrong without shaming.
10. **Trauma-aware.** Content notice at start, Calm Mode (no timers, reduced
    shake/sound), Skip and Pause in every scene.

## Verification workflow (before launch)

1. For each hazard file, check every phase step, choice feedback and learn
   card against the sources listed in that file. Record reviewer name, date
   and source edition/URL in your own records (not in the game data).
2. Check `data/myths.json` (32), `data/alerts.json` (16), `data/gobag_items.json`
   (30), `data/hazard_hunt.json` (14) and `data/glossary.json` (54) the same way.
3. Confirm no number, depth, distance, quantity or phone number has crept in.
4. Confirm region-dependent items are flagged and worded as "depends on your
   area".
5. Expert review (below). Fix everything flagged.
6. Update `verifiedOn` to the actual verification date and remove
   "— verify before launch" only for items genuinely verified.
7. Re-verify during the voting period; keep a visible "Report an error" link
   (email or form) and fix reported errors fast.

## Expert review checklist

Ask at least one qualified reviewer per area to read the relevant content:

- [ ] Disaster-management professional — all 8 hazards, alerts, scoring rules
- [ ] Doctor or nurse — heat wave, cold wave, smog, first-aid and inhaler items
- [ ] Firefighter / fire-safety officer — house fire chapter and hazard hunt
- [ ] Person with lived disaster experience — tone, content notice, Calm Mode
- [ ] Accessibility reviewer — subtitles, plain language, colour-blind-safe icons
- [ ] Local reviewer per target region — evacuation routes, shelter norms,
      building types, terminology

Reviewer sign-off (name, role, date, files reviewed, changes made) should be
kept with project records before launch.

## Per-hazard official sources to check

| Hazard | Primary official sources to verify against |
|---|---|
| h01 River flood | National + provincial disaster management authorities; meteorological department flood forecasts; Pakistan Red Crescent; IFRC flood guidance |
| h02 Urban flooding | Provincial disaster management authority; meteorological department heavy-rain warnings; municipal drainage/utility guidance; IFRC |
| h03 Earthquake | National disaster management authority; recognized civil-protection Drop-Cover-Hold guidance; IFRC; local building guidance (region-dependent) |
| h04 Heat wave | WHO heat guidance; meteorological department heat warnings; Pakistan Red Crescent; IFRC heat guidance |
| h05 House fire | Local fire service; recognized fire-safety guidance; gas utility safety guidance |
| h06 Landslide | National + provincial disaster management authorities; meteorological department rain warnings; road/highway authority reports |
| h07 Smog | WHO air-pollution guidance; official air-quality reporting for the city; meteorological department |
| h08 Cold wave | WHO cold guidance; meteorological department cold warnings; gas utility carbon-monoxide guidance |

## Data schemas (summary)

- Hazard: `{id,title,tagline,icon,scene,timeOfDay,weather,verifiedOn,sources[],
  difficulty:{calm:{timers:false,shake:0.4},standard:{timers:true},
  challenge:{extraTwists:true}}, phases[4 × {id,title,intro,steps[2–3 ×
  {id,prompt,choices[3 × {text,safe,feedback,score{prepared,informed,acted,
  cared,recovered}}],learn}]}], learnCards[6–9 × {phase,title,what,why,
  regionDependent,verifiedOn,sources}], scoring:{prepared:30,informed:20,
  acted:30,cared:10,recovered:10}}`
- Unsafe choices score 0 and trigger gentle Pause-and-Learn feedback; the game
  never subtracts below zero and never ends in failure.
- `learn_cards.json` is the aggregate index of the 72 cards embedded in the
  hazard files, with stable ids (`lc_<hazard>_<n>`).

## Style rules

Calm, specific, never alarmist. Short sentences. Plain English; explain every
local term. No blaming. No jokes about suffering. Children are never depicted
in peril beyond mild worry; flames and water never touch characters.
