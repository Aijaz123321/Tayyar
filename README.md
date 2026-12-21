# Tayyar: Disaster-Ready Pakistan

**Be ready before it rises.** ("Tayyar" means "ready" in Urdu.)

A 3D preparedness game and toolkit for Pakistani families: guide the fictional
Rashid family through river floods, urban flooding, earthquakes, heat waves,
house fires, landslides, smog and cold waves. Pack a go-bag, read the warning,
act in an animated 3D scene, recover — and finish with a Readiness Score and a
printable Family Emergency Card.

Built by Aijaz Shaikh.

> Educational guide only — not an official service and not a replacement for
> official alerts. Always follow the warnings and instructions of the
> authorities in your area. All characters and places are fictional.
> This game includes simulated emergencies; you can skip any scene or switch
> to Calm Mode at any time.

## Run it

One page, no backend. Content loads from JSON, so serve the folder over HTTP:

```bash
cd Tayyar
python3 -m http.server 8000
# open http://localhost:8000
```

Or publish the folder on GitHub Pages / any static host. Three.js loads from a
pinned CDN; if it or WebGL is unavailable the game falls back to Lite 2.5D
mode, and embedded fallback content keeps it playable even from a local file.
Add `?debug=1` for an FPS / state panel.

## What's inside

```text
index.html            the complete game (Three.js 3D + DOM UI, vanilla JS)
data/
  hazards/            8 hazard scenario JSONs (Prepare/Warning/Event/Recovery)
  story.json          the Rashid family + chapter arc
  gobag_items.json    go-bag items, weights, traps
  hazard_hunt.json    home hazards to find and fix
  myths.json          Myth vs Fact bank
  alerts.json         fictional alert-reader examples
  glossary.json       plain-English terms
  learn_cards.json    Before / During / After cards
  achievements.json   30 achievements
  sources.json        official sources the content is based on
  manifest.json       every data + asset path
assets/
  ui/brand/           hero village + Rashid family key art, logo, favicon, OG
  ui/cards/           hazard scene cards, home cutaway, go-bag key art
  ui/icons/           hazard + item icons
  ui/lite/            Lite-mode fallback stills
  models/             low-poly kit pieces (.glb) + character portraits
  textures/ skies/ fx/ materials, sky gradients, effect sprites
  audio/              music stems, ambience, SFX, subtitles.json
tools/
  generate_assets.py  regenerates the procedural asset pack + audio
docs/
  BUILD_PLAN.md       the complete original build plan (Parts A–D)
  CONTENT_GUIDE.md    verification protocol + expert-review checklist
```

## How it plays

- **Story / Quick Drill:** 8 hazards × Calm/Standard/Challenge, four phases
  each, decision steps in animated 3D scenes. Unsafe choices trigger a gentle
  Pause and Learn — there are no fail screens.
- **Modules:** Go-Bag Challenge, Home Hazard Hunt, Family Plan Builder
  (printable Family Emergency Card PNG, emergency numbers left blank for you
  to fill in), Myth vs Fact, Alert Reader, Learn Library, Neighborhood Hero.
- **Readiness Score:** Prepared 30 + Informed 20 + Acted 30 + Cared 10 +
  Recovered 10, with ratings, achievements, certificate/share-card PNG export,
  and passport-code saving. Nothing is uploaded; data stays on your device.

## Content safety

Every instruction is structured for verification against official sources
(disaster-management authorities, meteorological department, Red Crescent,
rescue services, WHO/IFRC guidance) — see `docs/CONTENT_GUIDE.md`. No phone
numbers, depths or quantities are invented; items carry `verifiedOn` and
`sources` and must be expert-reviewed before launch.

## Credits

Design and build: Aijaz Shaikh. Key art generated for this project; procedural
assets and synthesized audio from `tools/generate_assets.py`. All characters,
places and alerts are fictional; no real agency branding is used.
