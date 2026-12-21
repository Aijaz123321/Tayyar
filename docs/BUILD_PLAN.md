Tayyar: Disaster-Ready Pakistan
Extremely detailed build plan: game design, 3D motion specs for every action, animation systems, every asset prompt, audio, data, and the repo guide.
Tagline: Be ready before it rises. (“Tayyar” means “ready” in Urdu.)
This document is written so anyone (you, a teammate, or an AI builder) can create the whole project from scratch. Five parts:
• Part A: Vision, safety principles, modules, the eight hazard scenarios, the story family, scoring, the information layer, visual design and the landing page.
• Part B1: The 3D engine and the motion systems (water, fire, smoke, shaking, heat, cameras, characters, lighting, audio).
• Part B2: The Action Motion Catalog: a motion spec for every player action (camera, character clip, objects, effects, audio, interface, timing).
• Part C: Every asset prompt (3D models, character animation clips, textures, effects, interface, audio).
• Part D: Technical architecture and data, the repo guide, content verification rules, ethics, QA, timeline, launch and handoff.
PART A: VISION AND DESIGN
1. The One-Page Pitch
Pakistan lives with floods, earthquakes, heat waves, fires, landslides, smog and cold waves. Most families know the danger but have never practiced what to do. Safety information exists, but it is scattered, dry and easy to ignore.
Tayyar turns preparedness into something people can see, feel and practice. It is a cinematic 3D web experience where you guide a fictional family through eight hazards across a year. In each one you prepare (pack a go-bag, secure the home), read the warning, act during the event in a fully animated 3D scene, and recover afterward. You finish with a personal Readiness Score, a printable Family Emergency Card, and a certificate you can share.
It is the hackathon’s “a tool your neighborhood actually needs” made into an experience people want to open, replay and send to their relatives.
2. Who It Is For and Why It Wins
For my people: Pakistani families, schools, neighborhoods and the diaspora who worry about relatives back home. It speaks to lived experience (the monsoon, the heat, the winter gas heater) with respect and without fear tactics. Everyone else (the US-based SkyCastle team) sees a world-class piece of public-interest design, with every local term explained.
How it maps to the judging criteria in the hackathon PDF:
1.  Made for its people: it serves a real, serious need and is built around local hazards, homes, streets and habits.
2.  It works: one self-contained page, no backend, content in data files, a Lite mode for weak phones. The printable emergency card works offline.
3.  Easy to use: pick a hazard or follow the story; every action is a tap or a drag; plain language throughout.
4.  Clear entry: “A 3D preparedness game and toolkit that teaches Pakistani families what to do in floods, earthquakes, heat waves and more, and gives them a printable family plan.”
5.  Crowd prize: the visuals are dramatic and screenshot-ready, the Readiness Score is shareable, and “send this to your family group” is a natural, kind way to spread it.
3. Safety, Tone and Trauma-Sensitive Design (Read This First)
Because the subject is real danger, these principles come before every other decision:
1.  Information must be verified. Every instruction is checked against official sources (national and provincial disaster management authorities, the meteorological department, the national Red Crescent society, recognized rescue services, and established international guidance such as the Red Cross and the World Health Organization) and a second reputable source. Each item carries verifiedOn and sources fields. Nothing is invented.
2.  No false precision. Do not state phone numbers, distances, depths or quantities unless verified. Show “Look up and save your local emergency numbers” with a blank field in the Family Card rather than guessing numbers.
3.  Not a replacement for official alerts. A visible disclaimer on the landing page, the start screen and the export cards: “Educational guide. Follow official warnings and instructions from authorities.”
4.  Hope and agency, not fear. The tone is calm, practical and encouraging. No jump scares, no gore, no dead or injured bodies, no depiction of children in peril beyond mild worry. Success is framed as “you and your family are safe”.
5.  Trauma-aware. Many players have lived through the 2005 earthquake, the 2010 and 2022 floods, or fires. The game opens with a gentle content notice (“This game includes simulated emergencies. You can skip any scene or switch to Calm Mode.”). Calm Mode removes timers, reduces shaking and sound intensity, and shows safety guidance up front. Every scene has a visible Skip and Pause button.
6.  Respect for loss. No jokes about victims or about suffering. Lighthearted moments only come from family warmth (a child’s questions, the cat), never from the disaster itself.
7.  Fictional characters and places. The family and their village and city are invented. No real victims, communities or incidents are depicted or named.
8.  Privacy. The game never asks for real addresses, phone numbers or ID numbers. The Family Card is filled in by the user on their own device and never sent anywhere.
9.  Accessibility. Subtitles for all audio, motion sensitivity options, plain language, color-blind-safe icons.
4. Scope Tiers
• Tier 1, MVP (2 to 4 days): a polished landing page, 3 hazards in 3D (river flood, earthquake, heat wave), the Go-Bag Challenge, the Family Plan Builder, Myth vs Fact, the Readiness Score, and printable cards. Stylized 3D scenes with a small set of reusable models.
• Tier 2, Full (7 to 10 days): all 8 hazards, the full Story Mode with the Rashid family, Home Hazard Hunt, Alert Reader, Neighborhood Hero tasks, adaptive audio, achievements.
• Tier 3, Dream: Urdu and regional-language modes, voiced guidance, a classroom mode (a teacher shares a link and a class code), AR-style “scan your room” tips, and community-contributed neighborhood maps if a backend becomes available.
Because all content is data-driven, adding a hazard later means adding a data file and a few models, not rewriting the engine.
5. The Modules
1.  Story Mode: The Rashid Family Year. Eight chapters, one per hazard, each in four phases: Prepare, Warning, Event, Recovery. The family’s choices carry over (a go-bag packed in chapter 1 helps in chapter 4).
2.  Quick Drill. Pick any hazard and replay a single 3D scenario at three difficulty levels.
3.  Go-Bag Challenge. A 3D storeroom with shelves of items. Pack a family go-bag in 2 minutes within a weight and space limit. Items are scored by importance, and some are traps (a heavy decorative item, a flammable candle).
4.  Home Hazard Hunt. A 3D house you can orbit. Find and fix hazards (a tall cupboard not fixed to a wall, blocked exit, exposed wiring, a gas heater without ventilation, medicines out of reach, no smoke alarm).
5.  Family Plan Builder. A guided form that produces a printable Family Emergency Card (meeting points, contacts to fill in, medical needs, evacuation routes, go-bag checklist).
6.  Neighborhood Hero. Short helper tasks: check on the elderly neighbor, carry water to a family, guide children to a shelter, share a warning with the street.
7.  Myth vs Fact. A fast, animated quiz that corrects common myths, with a kind explanation.
8.  Alert Reader. Learn to read a (fictional) weather warning, color-coded alert levels, and a river-level gauge, and decide what to do at each level.
9.  Learn Library. Illustrated Before, During and After cards for each hazard, with a glossary and an “official sources” page.
6. The Eight Hazard Scenarios
All guidance below is the design intent and must be verified against official sources before publishing (Part D). Each scenario is a self-contained 3D level with three difficulty settings (Calm, Standard, Challenge).
6.1 River Flood (village on a riverbank)
• Setting: a mud-brick and concrete village by a wide river at dusk, fields, a bridge, a raised embankment, a school on higher ground.
• Learning goals: act on warnings early, evacuate to higher ground before the water arrives, never walk or drive through floodwater, secure documents and medicines, switch off electricity safely if it can be done safely, treat drinking water, stay away from floodwater afterward.
• Arc: rising river gauge, rain, water spreading across fields, family gathers go-bag and animals, the walk to the embankment, shelter, waiting, recovery.
• Challenge twists: a blocked path, a neighbor who needs help, a child who is scared, a phone low on battery.
6.2 Urban Flooding (city street in monsoon)
• Setting: a dense city lane with an underpass, drains, electric poles, cars, shops.
• Learning goals: avoid underpasses and open drains, keep away from electric poles and cables in water, move vehicles and valuables upward, keep phones charged, know the safest route.
• Arc: sudden heavy rain, water rising in the street, traffic jams, choices about staying or moving.
6.3 Earthquake (two-storey home and a school)
• Setting: a city home with a living room, a kitchen, stairs and a bedroom; also a classroom.
• Learning goals: Drop, Cover and Hold On, stay away from windows and heavy furniture, protect your head and neck, wait until the shaking stops, expect aftershocks, evacuate only when it is safe, check for gas leaks, assemble at the meeting point.
• Arc: a calm morning, sudden shaking (with a 3 second warning rumble), objects fall, the shaking stops, the family regroups, aftershock, recovery.
6.4 Heat Wave
• Setting: a hot afternoon in a city neighborhood with a shaded courtyard, a bus stop, a school, a market.
• Learning goals: hydration and oral rehydration, staying in the shade or cool areas, avoiding the hottest hours, loose light clothing, recognizing heat exhaustion and heat stroke signs, checking on the elderly and children, never leaving anyone in a parked car.
• Arc: a rising temperature, a power cut, decisions about travel and shelter, helping neighbors.
6.5 House Fire
• Setting: a family home at night with a kitchen, living room and two exits.
• Learning goals: smoke alarms, a practiced escape plan with two ways out, get low under smoke, feel doors before opening, close doors behind you, never go back inside, meet at the meeting point, call emergency services from outside, stop-drop-roll if clothes catch fire, gas cylinder and heater safety.
• Arc: a spark, smoke fills the hallway from above, the family escapes, the meeting point head-count.
6.6 Landslide (mountain road)
• Setting: a mountain highway during heavy rain with a small village below.
• Learning goals: avoid steep slopes and roads during heavy rain, recognize warning signs (new cracks, tilted trees and poles, muddy streams, unusual sounds), move away from the path of debris, do not cross a road covered by debris, report hazards.
• Arc: rain, warning signs, decision, rumble, debris crossing the road, rerouting.
6.7 Smog
• Setting: a city in winter haze, a school, a home, a street.
• Learning goals: check air quality, limit outdoor exposure, use a well-fitting protective mask when outside, keep windows closed during the worst periods, protect children, the elderly and people with breathing problems, avoid burning waste.
• Arc: worsening air color, a school trip decision, a child with breathing trouble, a community action.
6.8 Cold Wave
• Setting: a mountain or northern-plains home in a hard winter, a gas heater, a coal stove, a wool blanket.
• Learning goals: layers, safe heating with ventilation (carbon monoxide danger), keeping warm and dry, signs of hypothermia, checking on neighbors, safe food and water.
• Arc: a falling temperature, a power outage, heater decisions, a neighbor in need.
7. The Story Family: The Rashids (Fictional)
• Abbu (Tariq): a driver, practical, optimistic, sometimes overconfident.
• Ammi (Nasreen): a school teacher, organized, keeps the family folder of documents.
• Dadi: the grandmother, uses a cane, takes daily medicine, tells stories, wise and funny.
• Sana (16): tech-savvy, reads the alerts on her phone, a natural helper.
• Hamza (8): curious, asks the questions players need answers to, has mild asthma (so the inhaler matters in the go-bag and in smog).
• Zoya (baby): needs special items (milk, diapers, a blanket).
• Mitho (the cat): the comic relief, always hiding in the worst place.
• Neighbors: Chacha Rafiq (an elderly shopkeeper living alone), Baji Shehnaz (a nurse), the Khan family with a wheelchair user.
The cast is diverse in age and ability. Each hazard highlights different needs, so players learn that preparedness includes everyone.
8. Scoring: The Readiness Score
A score from 0 to 100 built from five parts:
1.  Prepared (30): go-bag quality, home hazards fixed, plan completed.
2.  Informed (20): correct reading of alerts, correct answers in Myth vs Fact.
3.  Acted (30): timely, correct actions in the scenarios.
4.  Cared (10): helping neighbors and family members with special needs.
5.  Recovered (10): safe choices after the event.
Ratings: Getting Started, Prepared, Ready, Tayyar Champion. The score unlocks badges and outfits and a shareable card. There are no “fail” screens: a mistake shows a gentle Pause and Learn replay that explains what would be safer, then lets you try again.
9. The Information Layer
• Learn cards: each hazard has Before, During and After cards with short, plain-language steps and a small animated illustration.
• Myth vs Fact bank: 60 myths in Tier 2 (for example, myths about shelter locations, “doorways are the safest place in an earthquake”, “drinking a lot of tea hydrates you in the heat”; each myth is verified before use).
• Glossary: every term explained (alert level, evacuation, aftershock, ORS, heat stroke, carbon monoxide, AQI, embankment).
• Official sources page: a list of the official organizations the content is based on, with a note to check their latest instructions.
• Checklists: go-bag, home safety, family plan, shelter-in-place kit, with a printable version.
• “Verified on” labels: every card shows its date and source name.
10. Design Language
The look is “calm cinematic 3D”: stylized, softly lit 3D scenes with warm human details, a hopeful palette even in dramatic moments, and clean, friendly interface elements.
Principles:
• Stylized realism: low-to-mid poly models with painterly PBR textures, baked soft lighting and gentle post-processing (bloom, subtle depth of field, film grain). Warm and welcoming, not gritty.
• Light tells the story: golden hour for calm, cool teal for tension, amber for safety. The family’s home glows warmly in every storm.
• Motion with weight: water, smoke, fire and falling objects follow believable physics. Characters move with real motion-captured animation.
• Clear affordances: interactive objects softly pulse and highlight on hover.
• No fear imagery: no blood, no bodies, no panic crowds; tension comes from time, weather and sound, never from harm.
Palette:
• Calm: soft sky #cfe8f3, warm sand #f0d9b5, sage #8fae8b, home glow #ffc872.
• Alert: amber #f5a623, warning orange #e8742a, deep alert red #c0392b (used sparingly).
• Water: shallow #6fc1c9, deep #1d6a8c, flood brown #8a6f4e.
• Safety: go-green #2e9e6b, shelter blue #2f6fb3.
• Neutral UI: ink #1b2430, paper #fbf7ee.
Typography: a friendly, clear rounded sans for UI (Nunito or DM Sans), a warm serif for headings (Fraunces), and a calm handwriting font for notes on the Family Card (Caveat). Minimum 16 px body text on phones.
11. Landing Page: Full Specification
The landing page is a short cinematic that shows the idea in 20 seconds.
11.1 Hero (a 3D scene, full screen)
• Scene: a calm riverside village at golden hour, rendered in real-time 3D. A family walks along the embankment, smoke curls from a chimney, birds fly across a warm sky, the river glints. The camera drifts slowly with parallax from the mouse or device tilt.
• The turn (auto-plays once after 4 seconds, skippable): clouds roll in, the light cools, rain begins, the river rises visibly and reaches the fields. The family looks up, picks up their go-bag and walks to the higher ground. The scene resolves to warm dawn light, the family safe at the shelter.
• Headline: “Be ready before it rises.” The text appears at the dramatic moment and settles at the calm moment.
• Subline: “Play through floods, earthquakes, heat waves and more. Build your family’s plan in minutes.”
• Primary button: “Start Your Readiness Journey” (a gentle glow pulse). Secondary: “Take the 60-second check”.
• Corners: sound toggle, Calm Mode toggle, language note, a small “Made for my people: Pakistan” tag, and the disclaimer link.
11.2 The 60-Second Readiness Check
A fast, friendly 5-question quiz embedded on the page (do you have a go-bag, a meeting point, saved emergency numbers, a plan for elders, a safe place for documents). It ends with an animated gauge and an instant “starter score” with a call to action to improve it. Highly shareable.
11.3 Section: Eight Hazards, Eight Worlds
A horizontal 3D carousel of eight miniature scenes in glass domes, each slowly animating (a river rising, a building trembling, a heat shimmer, a flame flicker, a slope slipping, a smog haze, a snowfall). Hover or tap reveals the hazard’s name and a one-line promise.
11.4 Section: Meet the Rashids
The family stands together in 3D and each member waves when you hover. A short caption introduces each person and the special need they teach (Dadi: mobility and medicine; Hamza: asthma; Zoya: baby supplies).
11.5 Section: Pack the Go-Bag (live demo)
A small interactive 3D shelf with 8 items. Drag items into the bag and a meter shows the bag’s readiness. It teaches the idea in 15 seconds.
11.6 Section: Your Family Emergency Card
A flip animation shows the printable card being filled in and a preview with a download button.
11.7 Section: How It Works and Why It Exists
Three animated steps (Prepare, Practice, Protect). A warm message about why this was built, credit to Aijaz Shaikh, VibeFlow and SkyCastle, the official sources list, and the prominent disclaimer.
11.8 Final Call to Action
A calm scene of a family sharing tea in a lit home while the rain falls outside. Button: “Start Your Readiness Journey”. A “Share with your family” button.
11.9 Micro-Interactions
• Cursor: a small glowing lantern that lights nearby objects.
• Buttons: soft glow, a gentle press-in, a quiet chime.
• Idle for 20 seconds: Hamza waves and asks, “Do you have a go-bag?”
• A progress bar shaped like a river level that rises as you scroll, ending at a safe-ground marker.
PART B1: THE 3D ENGINE AND MOTION SYSTEMS
12. Rendering Approach and Budgets
Engine: Three.js (version r128, loaded as a normal script from cdnjs, which also hosts the matching GLTFLoader, EffectComposer, UnrealBloomPass and ShaderPass scripts). A single page, no build step, no backend.
Why real 3D: water that rises around real objects, smoke that fills a room from the ceiling down, a camera that moves with weight, and characters animated from motion-capture clips all need real geometry and real time. It is also the clearest way to show “3D motion graphics of every action”.
Budgets (mid-range phone target, 30 to 60 fps):
• Triangles in view: under 250,000 (under 400,000 on desktop).
• Draw calls: under 150 (use instancing and merged static geometry).
• Textures: 1024 px maximum on phones (2048 px for hero assets on desktop), compressed to WebP in the glTF.
• Shadows: one directional light, a 1024 shadow map on phones (2048 on desktop), a tight frustum around the action.
• Pixel ratio: capped at 1.5 on phones and 2 on desktop. Dynamic resolution: if the frame time exceeds 24 ms for 2 seconds, drop the pixel ratio by 0.15 (down to 0.75); raise it again when stable.
• Particles: under 1,500 active on phones.
• Lite mode (automatic): if WebGL fails, or the device is very slow, the game switches to a 2.5D fallback: pre-rendered still images per scene with CSS parallax and animated overlays, and the same decisions and scoring. Nobody is locked out.
13. World Scale, Units and Conventions
• 1 unit = 1 meter. Adults 1.6 to 1.75 m, children 1.0 to 1.3 m, doors 2.1 m, ceilings 3.0 m, stair step 0.18 m.
• Y up. Characters face +Z in their rest pose; origin at the feet.
• Frame timing: variable render rate with a fixed 60 Hz simulation step (physics, water level, timers), interpolated for rendering.
• Naming: objects use lowercase names with prefixes (prop_, char_, env_, fx_) so the code can find them.
• Interaction layers: objects flagged interactive get a pulse highlight and a hit proxy (an invisible simplified collider) for easy tapping on phones.
14. The Camera System
Every module uses one of five camera rigs. All camera motion uses damped springs, never linear jumps.
1.  Cinematic rail (intros, route reveals, endings): the camera moves along a Catmull-Rom spline with a look-at spline, duration 4 to 8 seconds, easeInOutCubic, with a slow handheld sway (0.15 degrees, 0.4 Hz).
2.  Third-person follow (scenarios): distance 4.5 m, height 2.2 m, field of view 45 degrees, a damped follow (stiffness 6, damping 0.9) with a look-ahead of 1.2 m in the walking direction, and collision pull-in when walls are close.
3.  Plan view (Family Plan, hazard hunt overview): an elevated 60 degree angle with a slow orbit; pinch to zoom.
4.  Orbit (house inspection): the player drags to orbit with inertia (friction 0.92 per frame) around the house center; limits keep the camera outside walls (walls fade when between camera and focus).
5.  Close-up (go-bag shelf, kitchen counter, first-aid kit): a near-orthographic feel, field of view 30, with a soft depth-of-field blur on the background.
Camera shake (trauma model): shake = trauma squared. trauma rises with events (a footstep impact 0.05, a thunder clap 0.25, an earthquake 0.6 to 1.0) and decays by 1.2 per second. Offsets come from 3D Perlin noise (position amplitude 0.12 m, rotation amplitude 2.5 degrees at maximum, noise frequency 8 Hz). In Calm Mode all amplitudes are multiplied by 0.35.
Cuts and transitions: prefer continuous camera moves. When a cut is needed, use a 250 ms cross-dissolve with a short whoosh. Never cut during an earthquake or fire; the camera moves with the player.
15. Character Animation System
• Skeleton: one shared humanoid rig (about 24 bones: hips, spine x2, neck, head, shoulders, arms, forearms, hands, thighs, shins, feet, toes) so all clips work on all characters. Child characters use the same rig scaled with proportion tweaks.
• Playback: Three.js AnimationMixer per character, with an action per clip. A state machine (idle, walk, run, crouch, crawl, climb, carry, interact, react) selects clips with cross-fades of 0.2 s (0.35 s for slow actions like crouching).
• Speed matching: walk and run playback rate = actual speed / clip reference speed, so feet never slide. Reference speeds: walk 1.4 m/s, run 3.6 m/s, carry-walk 1.0 m/s, crawl 0.5 m/s, wade-walk 0.8 m/s.
• Layered animation: an additive breathing and blink layer runs on every idle character; shiver (cold), pant (heat) and cough (smoke) are additive layers that blend on top of base clips.
• Look-at: the head and eyes turn toward points of interest with a 150 ms lag and a 70 degree limit.
• Hand sockets: left and right hand bones have named sockets so props attach in the right place (a bag strap on the shoulder, a bottle in the hand, a child’s hand held, a torch).
• Foot placement: a simple raycast to the ground adjusts the hips and feet on stairs and uneven terrain; on stairs a dedicated clip handles the rhythm.
• Faces: a small set of blend shapes (blink, smile, worry, surprise, effort) driven by the story state.
• Background people: use instanced meshes with vertex animation textures (baked animation into a texture) so 40 background characters cost almost nothing.
• Interaction with the family: followers use steering (follow, keep 1.2 m spacing, wait at doors) so the family walks as a group.
16. Water Simulation (Floods)
Water is the signature effect and must look believable and be physically readable (depth is important to the lessons).
• Surface: a subdivided plane (256 x 256) with a custom shader using Gerstner waves (4 summed waves: amplitudes 0.04, 0.025, 0.015, 0.01 m; wavelengths 6, 3.5, 2, 1.1 m; directions aligned with the river flow with small variations). For urban flooding the amplitudes are halved (it is shallow and choppy).
• Flow: a flow map texture (baked per level) gives each point a direction. The shader scrolls two normal maps along the flow vector with a time offset blend (to avoid visible repetition). Flow bends around bridge piers, houses and trees because the flow map is painted that way.
• Depth and color: a baked depth map (top-down) lets the shader color the water from shallow turquoise to deep blue-green, and from muddy brown when it is flooding (turbidity increases with flow speed). Near-shore pixels fade into foam.
• Foam: a shoreline distance texture plus a noise mask makes foam at edges and behind obstacles, animated at 0.3 m/s.
• Reflection and refraction: a low-resolution cube map for sky reflection and a screen-space distortion for refraction (strength 0.02 at 1 m depth), with a Fresnel blend.
• Rising water: the water level L(t) follows a curve from L0 to Lmax with an ease-in-out (smoothstep) and a small random surge component (plus or minus 0.03 m every few seconds). The curve is set in the scenario script and the river gauge UI reads from it so what the player reads matches what they see.
• Wading physics: speed multiplier = 1 minus 0.6 times (depth / 1.0 m), and unsafe flag when depth exceeds 0.3 m or flow speed exceeds a threshold. Characters in unsafe water show a stumble animation and a gentle “pause and learn” message (never danger-to-life drama).
• Floating debris: planks, buckets, plastic chairs and straw bundles use a buoyancy model: vertical position follows the wave height with 0.2 damping, horizontal drift follows the flow vector at 60 percent of flow speed, and slow random rotation.
• Interactions: footsteps and wheels create expanding ring ripples (a decal shader that scales from 0 to 0.6 m over 0.8 s while fading) and spray particles; objects submerged get a wet darkening (material roughness down, color multiply 0.75) up to the waterline.
• Rain: two layers. A near layer of 800 camera-attached streaks (length scales with speed, wind angle 12 degrees) and a far layer drawn as a scrolling alpha texture on a large cylinder. Splash rings on the water and ground; drips from roof edges as small instanced droplets.
17. Fire and Smoke (House Fire)
• Flames: camera-facing billboards with an 8 x 8 flipbook (64 frames, 24 fps), additive blending, a noise-driven vertical scale. Each flame cluster has a point light whose intensity flickers with noise between 0.7 and 1.2 and whose color shifts between orange (#ff8a2b) and yellow (#ffc14d).
• Sparks and embers: 40 small points per fire, rising with turbulence, cooling from yellow to red to transparent over 1.5 seconds.
• Smoke: layered translucent billboards (soft noise sprites) rising and rolling along the ceiling. Smoke obeys one simple, readable rule: a smoke layer that descends from the ceiling over time, smokeBottom(t) = ceilingHeight - descentRate * t. Visibility and the coughing effect are computed from the character’s head height versus the smoke bottom. Crouching or crawling keeps the head below the layer, so the screen stays clearer and the character does not cough. This makes the “get low” lesson physically visible.
• Visual feedback: inside smoke, a gray-brown fog density increases (0.02 to 0.12), color grade desaturates, the post-process adds soft blur at the edges, and the camera lowers with the crouching character.
• Heat distortion: a refraction shader on a quad behind the flames wobbles the background slightly.
• Door heat check: touching a door shows a small thermal meter (cool, warm, hot) rather than gore or danger; a hot door prompts “choose another way out”.
• Alarm: a smoke alarm with a visual pulsing light ring and a periodic beep.
• No harm depicted: flames never touch characters. The scene is a race to leave calmly, with a kind “pause and learn” if a wrong choice is made.
18. Earthquake Shaking
Shake timeline (Standard difficulty, about 14 seconds):
• 0.0 to 3.0 s, the warning: a low rumble builds (sound only plus a tiny camera tremble, amplitude 0.01 m), a cup rattles, a hanging lamp starts to swing, Mitho the cat bolts. This gives the player time to react.
• 3.0 to 4.0 s, onset: the ground motion ramps up (smoothstep) to the peak.
• 4.0 to 11.0 s, the strong phase: trauma 0.7 to 1.0, noise frequency about 5 Hz horizontal and 8 Hz vertical, lateral amplitude up to 0.12 m on the camera and 0.05 m of floor displacement applied to all dynamic props.
• 11.0 to 14.0 s, decay: trauma falls to 0 with an exponential tail.
• Aftershock: 40 to 60 seconds later, at 35 percent strength, lasting 5 seconds, so players practice again.
Environment motion:
• Props rattle: each prop has a rattle amplitude proportional to its mass (light items move more); they “walk” slowly toward table edges.
• Falling items (scripted, believable): books slide off a shelf at 5 s, a framed picture swings and drops at 7 s, a glass slides and shatters into a few large soft shards (no sharp-edge gore), a poorly secured tall cupboard tilts and falls into a safe empty area.
• Ceiling fan and lamp: a pendulum with period 1.8 seconds and a damping ratio of 0.1, swinging up to 25 degrees.
• Dust and debris: fine dust particles fall from the ceiling in puffs; small plaster flakes drop; a thin hairline crack decal fades in on a wall.
• Windows: rattle slightly; no breaking glass shown near characters.
• Light: the lights flicker once at the peak and may go off.
• Calm Mode: all amplitudes times 0.4, no cracking sounds, an extra visual guide arrow shows the safe spot.
19. Heat Wave Effects
• Heat haze: a full-screen distortion pass using scrolling noise (amplitude from 0 to 0.006 UV units, proportional to temperature above 38 degrees, strongest toward the horizon and over the road).
• Color and exposure: the grade shifts toward overexposed warm tones, bloom intensity rises from 0.25 to 0.6, the sun has a soft lens glow, and shadows are crisp and dark so “seek the shade” is visually obvious.
• Thermometer and hydration meter: a stylized thermometer and a water drop meter on the HUD, animated with a slow throb at high temperature.
• Body feedback (kind, non-graphic): characters slow their walk, fan themselves, wipe their foreheads, pant lightly, and move toward shade; a gentle flush tint on the face at high strain.
• Shade logic: shade volumes (under trees, awnings, buildings) lower the local temperature gradually (rate 0.5 degrees per second) with a visible cooling color grade shift and a cooler ambient sound.
• Ground shimmer: a reflective mirage patch on the road far away, with a water-like shimmer.
• Power cut: the fan slows to a stop over 6 seconds, a refrigerator hum fades, the room gets visibly warmer in tone.
20. Landslide, Smog and Cold Wave Effects
• Landslide: warning signs appear as small visual details (a new crack decal, a leaning pole, muddy runoff turning brown, small stones rolling). The slide itself is instanced rocks (200 rocks of 4 sizes) following scripted physics-like paths down a slope with a dust cloud (soft billboards, 4 seconds) and a deep rumble. The slope surface deforms using a vertex displacement mask. Characters are always shown at a safe distance, moving away.
• Smog: exponential fog density mapped to a visible air-quality index (AQI) from 0.003 (good) to 0.04 (very poor), with the fog color moving from sky blue to gray-yellow to brown. Distant buildings fade first. Particle haze drifts. A mask equip animation (strap, nose bridge pinch) clears a small portion of the screen blur as a metaphor, with an honest explanation card that masks reduce exposure but do not make the air clean.
• Cold wave: breath vapor (small soft sprites from the mouth socket every 3.5 seconds, drifting up and fading over 1.5 seconds), frost vignette at screen edges (texture overlay with opacity tied to cold exposure), shivering additive animation, snow or frozen breath on windows, warm light glowing from windows, a stove with safe ventilation shown by a visible draft arrow.
21. Lighting, Materials and Post-Processing
• Lighting: baked lightmaps for static environments, plus one real-time directional light with shadows for dynamic objects. A hemisphere light for fill. Local point lights for fire, torches, lamps and phone screens (maximum 6 active).
• Time-of-day presets: dawn (#ffd9b0 warm, long shadows), noon (#fffaf0, hard shadows), golden hour (#ffc872), dusk (#8da7d6), night (#2b3a67 plus warm interior glows), storm (#6b7b88, soft shadows).
• Materials: PBR (base color, roughness, normal, with ambient occlusion baked in). Wet materials reduce roughness and darken.
• Post-processing: bloom (strength per scene), a vignette (0.25), subtle film grain (0.03), a color LUT per mood (calm warm, tense teal, safe amber), and optional depth of field for close-ups. All can be reduced or disabled in Lite mode or in Reduced Motion.
• Sky: a gradient sky dome with a procedural cloud layer (two scrolling noise textures), a sun disc, and star points at night. Lightning: a short 80 ms soft flash (never strobing) followed by thunder after 1 to 4 seconds depending on distance.
22. The Interaction System
• Hover and tap feedback: interactive objects pulse softly (emissive 0.0 to 0.25, 1 Hz) and show a small contextual label. On touch screens, tap targets have generous hit proxies.
• Drag and drop: the picked object lifts 0.15 m, tilts slightly, follows the pointer with a spring (stiffness 180, damping 20), casts a stronger shadow, and snaps into valid slots with a small overshoot and a click sound. Invalid drops slide back with a gentle shake.
• Hold actions: some actions need a press-and-hold (for example holding Drop, Cover and Hold On, or holding a wet cloth over the nose). A circular progress ring fills while held.
• Hotspots: a glowing ring on the ground marks where to stand or go. A “Safe Zone” is a soft green dome with floating motes.
• Haptics: a subtle vibration on phones where available, on key moments only, and off in Calm Mode.
• Undo and replay: every decision phase can be undone once, and every scenario has a “Show me what is safer” replay with a ghost character demonstrating the better action.
• Guidance bubbles: a calm, optional guide (a friendly voice and subtitles) gives hints. In Calm Mode the hint arrows are always on.
23. Adaptive 3D Audio Engine
• Spatial audio: a Web Audio listener tracks the camera. Each sound source has a world position with an HRTF panner (distance model inverse, reference 2 m, rolloff 1.4).
• Adaptive music in 3 stems: calm (warm pad and a soft plucked instrument), tension (low drone and pulsing percussion), safety (a hopeful melodic phrase). Stems are layered with gain automation driven by a global tension value (0 to 1): calm fades down and tension fades up as the hazard intensifies, and the safety stem swells when the family reaches safety.
• Ambience: layers per hazard (wind, rain, river roar, crackle, distant sirens that are generic and not imitations of any specific service, birdsong at dawn). Volumes follow weather intensity.
• Ducking: guidance voice and important alerts duck music by 6 dB and ambience by 3 dB.
• Occlusion: a low-pass filter (cutoff 900 Hz) for sounds through walls; a reverb change when moving between indoor and outdoor.
• Subtitles: every spoken line has a subtitle; important sounds have captions (“[rumble builds]”).
• Calm Mode: lower overall intensity, softer alarms, no sudden loud stingers.
• Start rule: audio only starts after the first click or tap, with a visible sound button.
PART B2: THE ACTION MOTION CATALOG
This is the motion spec for every player action. Each action is described with the same fields so a developer or animator can build it without guessing:
• Trigger: what the player does.
• Cam: the camera move.
• Char: the character animation clip(s) (names match the clip list in Part C, section 36) and notable timing.
• Obj: how objects move.
• VFX: particle, shader and light effects.
• Audio: sounds.
• UI: the interface feedback.
• Time: duration.
All safety content in these actions is design intent and must be verified against official sources (Part D) before publishing. Where a step depends on local guidance, the game shows a “check official guidance” tag. In Calm Mode, shake and motion intensity are reduced, timers are off, and a guide arrow marks the target.
24. Common Actions (used in every hazard)
C1. Read the alert. Trigger: tap the phone icon. Cam: slow push-in over the shoulder to the phone, 700 ms ease. Char: phone_read (thumb scroll, head tilted 15 degrees). Obj: the phone screen slides in a banner from the top with a slight bounce. VFX: soft screen glow on the face. Audio: a gentle two-tone alert chime, then a quiet room tone. UI: the Alert Reader overlay opens with the alert level color. Time: 3 s.
C2. Gather the family. Trigger: tap “Call everyone”. Cam: pulls back to a wide shot, 800 ms. Char: call_out (hand to mouth), then each family member plays walk toward the meeting spot at their own speed (Dadi slower, Hamza running, Zoya carried). Obj: a meeting ring appears on the floor. VFX: soft light motes rising from the ring. Audio: family voices answering, footsteps. UI: head icons fill in as each person arrives. Time: 6 s.
C3. Pack the go-bag (item drag). Trigger: drag an item from the shelf to the bag. Cam: close-up, 3/4 view of the shelf and bag. Char: none (the hands are implied by the lift). Obj: item lifts 0.15 m, tilts 5 degrees, follows the pointer with a spring, then drops into the bag with a small settle bounce; the bag bulges slightly with each item and its zipper line closes at the end. Wrong items shake gently and slide back. VFX: a green sparkle for important items, a light puff of dust for heavy ones. Audio: item-specific sounds (water bottle slosh, torch click, paper rustle). UI: weight and space bars update with a spring; the checklist ticks with a small stamp. Time: 1.5 s per item.
C4. Check on a neighbor. Trigger: tap the neighbor’s door. Cam: follows the character to the door, then a gentle push-in. Char: walk, door_knock (3 knocks, 120 ms apart), wave_big. Obj: the door swings open with a slight overshoot. VFX: warm light spilling out. Audio: knocks, a door latch, a greeting. UI: a heart icon pops up and the Cared score ticks up. Time: 5 s.
C5. Help Dadi walk. Trigger: drag Dadi’s icon to the destination. Cam: a low side-tracking shot at the pace of the walk. Char: help_walk (the helper offers an arm, matches her pace of 0.7 m/s; Dadi uses her cane with a natural 3-beat gait). Obj: the cane taps the floor in sync with steps. VFX: none. Audio: slow footsteps, the cane tap, a quiet “thank you, beta”. UI: a gentle “slow and steady” label. Time: speed dependent (about 8 s).
C6. Carry a child. Trigger: tap Hamza or Zoya, then “Carry”. Cam: a medium shot rising slightly as the character stands. Char: pick_up_child (crouch, scoop, stand, 1.1 s) then carry_walk (1.0 m/s). Obj: the child attaches to the hip socket with a soft sway. VFX: none. Audio: a giggle or a calm “I’m okay”. UI: the carry icon appears on the HUD. Time: 2 s to pick up.
C7. Call for help. Trigger: tap the phone from a safe place. Cam: close to the face and phone. Char: phone_call (a steady, calm posture). Obj: the screen shows a blank dial pad and a note: “Use your local emergency numbers. Save them in your Family Card.” VFX: the soft screen glow. Audio: dial tones (generic), a calm voice from the guide. UI: a script card lists what to say (where, what happened, how many people, how to reach you). Time: 5 s.
C8. Reach the meeting point and count heads. Trigger: arriving in the meeting zone. Cam: rises smoothly into a wide high shot. Char: family relief_sigh, a group embrace for Hamza and Ammi, the cat jumps into Sana’s arms. Obj: head icons float above each person and tick. VFX: warm light blooms; the “safe zone” dome pulses once. Audio: a soft safety music stem swells. UI: “Everyone is here” banner with a green stamp. Time: 5 s.
C9. Pause and Learn (ghost replay). Trigger: after a less safe choice. Cam: the scene rewinds with a soft tape-rewind effect and returns to the decision point. Char: a translucent teal ghost character performs the safer action while the player’s character waits. Obj: the safer path glows. VFX: a time-ripple, hologram edge. Audio: a gentle chime and a calm explanation. UI: a short card: “Here is a safer choice, and why.” with a Try Again button. Time: 6 s.
25. River Flood Actions
F1. Watch the river gauge and decide. Trigger: tap the gauge. Cam: a smooth fly to the gauge post and a close-up on the scale. Char: the character looks at the gauge (look_at) and then toward the river. Obj: the water line moves up the post markings with a visible ripple. VFX: reflections shimmer on the gauge. Audio: river flow, distant thunder. UI: color zones (green, yellow, orange, red) with the safe action for each. Time: 4 s.
F2. Move documents and medicines up. Trigger: drag the folder and medicine box to the high shelf. Cam: interior 3/4 view. Char: pick_item, reach_up, place_item (a 1.2 s cycle). Obj: the documents folder goes into a clear waterproof bag with a satisfying zip motion, then onto the shelf. VFX: a small light ring on the shelf. Audio: plastic rustle, zipper, a thud. UI: tick marks on the Family Card checklist. Time: 5 s.
F3. Turn off the main power (only if safe and dry). Trigger: walk to the meter box and press the switch. Cam: a push-in to the box. Char: check_floor (looks down, taps the floor with a foot), push_switch. Obj: the lever clunks down. VFX: the lights in the house fade out in 300 ms. Audio: a switch clunk and a power-down hum. UI: a safety tip card “Only if you are standing in a dry place and it is safe. Check official guidance.” Time: 4 s.
F4. Move the animals. Trigger: tap the animal pen, then the high-ground marker. Cam: a side tracking shot. Char: lead_animal (walking beside the goats with a rope). Obj: 6 goats and a buffalo (instanced and animated) follow with slight lag and varied speed. VFX: dust puffs, wet hooves splash. Audio: bleats, hoof steps. UI: animal count tick. Time: 10 s.
F5. Walk to higher ground with the go-bag. Trigger: tap the shelter marker. Cam: a third-person follow, low and slightly behind, with the rising water visible behind. Char: the group moves with walk, carry_walk (bags), help_walk (Dadi), the child holding a hand. Obj: the water’s edge advances visibly behind them; bags sway. VFX: rain streaks, splash rings in puddles, the water shader’s foam. Audio: rain, steady footsteps in mud, a distant river roar, tension stem at 0.5. UI: a path arrow on the ground; a “distance to safe ground” bar. Time: 20 s.
F6. Refuse to cross floodwater. Trigger: the player chooses “Turn back” at a flooded path. Cam: a medium shot, with a slow dolly back. Char: hand_stop (a firm palm out), then turn_around. Obj: a red-orange hazard ring pulses on the water edge; the alternate route glows green. VFX: the hazard ring has a warning shimmer. Audio: a calm “not worth the risk”, a soft chime. UI: a label “Even shallow, fast water can sweep you off your feet. Check official guidance.” Time: 4 s.
F7. Help a neighbor onto the embankment. Trigger: drag Chacha Rafiq’s icon up the slope. Cam: a low-angle side view of the slope. Char: help_walk, climb_slope (steps of 0.4 m on a slope, using a helping hand). Obj: Rafiq’s walking stick plants in the mud. VFX: soil shifts slightly under steps. Audio: mud steps, breathing, “thank you, beta”. UI: Cared score tick. Time: 8 s.
F8. Make drinking water safe at the shelter. Trigger: tap the pot and then the stove. Cam: a close-up of the pot. Char: stir_pot. Obj: water slowly heats; bubbles rise from the bottom, then a rolling boil. A timer ring fills. VFX: steam curls, a faint rim glow. Audio: bubbling builds, then a gentle simmer. UI: a card “Use the method recommended by official guidance for your area.” Time: 6 s (the game compresses real time).
26. Urban Flooding Actions
U1. Avoid the underpass. Trigger: choose the detour sign. Cam: a high wide shot that shows the underpass filled with brown water. Char: look_at, then walk along the detour. Obj: a stopped, empty car floats slightly nose-down in the water (no people shown inside). VFX: the water surface reflects headlights, ripples from the rain. Audio: rain, car horns far away. UI: a label “Underpasses can fill quickly. Find another route.” Time: 5 s.
U2. Keep away from electric poles in water. Trigger: choose “Step back” when a pole stands in water. Cam: a medium shot with a gentle zoom on the pole base. Char: step_back, point toward the safe side. Obj: a red exclusion ring appears around the pole. VFX: a tiny, quiet crackle of light at the base (never a dramatic arc), an alert glow ring. Audio: a subtle hum and a soft warning beep. UI: a card “Stay well away from poles, wires and anything electrical in water.” Time: 4 s.
U3. Move the vehicle and the stock upward. Trigger: drag the motorbike to the ramp and the shop stock to the high shelf. Cam: a side view. Char: push_bike, lift_box. Obj: the bike rolls up the ramp with wheel rotation matched to speed. VFX: splash at wheels. Audio: engine off, wheel clicks, boxes thudding on a shelf. UI: tick marks. Time: 8 s.
27. Earthquake Actions
E1. Drop. Trigger: tap or press “Drop” at the first rumble. Cam: lowers 0.6 m with the character, 500 ms ease. Char: drop_kneel (to hands and knees in 0.8 s, an ease-out with a small bounce). Obj: items begin to rattle. VFX: dust motes shake loose. Audio: a deep rumble, a soft whoosh. UI: step 1 of 3 lights up (“Drop”). Time: 0.8 s.
E2. Cover (under a sturdy table or desk, or protect your head and neck). Trigger: drag to the table. Cam: a low angle looking under the table. Char: crawl_under (0.9 s), or cover_head (arms over head and neck) when no table is available. Obj: the table legs flex slightly as the floor moves. VFX: a thin dust sheet falls near the edge. Audio: the creak of wood, a rattling glass. UI: step 2 lights up (“Cover”). Time: 1 s.
E3. Hold on. Trigger: press and hold the table-leg grip button for the entire shaking. Cam: stays low and close with strong shake. Char: hold_on (one hand gripping the table leg, the body moving with it). Obj: the table slides 0.2 m in small jerks while the character moves with it. VFX: a hold ring fills around the grip icon. Audio: the rumble peaks, the sound of falling items far away. UI: step 3 lights up (“Hold On”); a progress bar fills until the shaking ends. Time: about 10 s.
E4. Stay away from windows and heavy furniture. Trigger: choose the sheltered corner or the table instead of the window. Cam: a tracking shot. Char: crouch_walk (a quick low shuffle). Obj: a window rattles but remains intact; a wardrobe stands behind a safe distance ring. VFX: a red outline pulses on glass and tall furniture to show the hazard zones. Audio: glass rattle. UI: hazard labels. Time: 3 s.
E5. Protect someone who cannot get to the floor. Trigger: choose “Help Dadi”. Cam: a medium side view. Char: Dadi uses protect_head while seated (lock chair or stay seated and bend over, covering her head and neck with arms), the helper uses cover_head next to her. Obj: Dadi’s cane lies safely beside her. VFX: none. Audio: reassuring voice. UI: a card “If you cannot get down, bend over and protect your head and neck. Check official guidance for your situation.” Time: 5 s.
E6. After shaking: check for hazards. Trigger: the shaking stops. Cam: a slow orbit around the room. Char: stand_up_slow, look_around, sniff_air (a gas check), point. Obj: hotspots appear on a cracked wall, a fallen shelf and the kitchen gas tap. VFX: dust slowly settling in sunbeams. Audio: silence with quiet dust and a distant dog bark. UI: a checklist “Check people, then hazards”. Time: 6 s.
E7. Evacuate to open ground by the stairs. Trigger: tap the exit. Cam: a follow cam on the family. Char: walk_stairs, carry_walk, help_walk. Obj: they avoid the fallen shelf; a door sticks and the character pushes it open. VFX: a dust haze in the stairwell, light through a doorway. Audio: footsteps, a calm voice. UI: a path arrow. Time: 12 s. At the aftershock the family drops and covers again with drop_kneel (the game checks you remember).
E8. School drill. Trigger: ring the bell. Cam: a wide classroom shot. Char: 30 background children (instanced), each doing crawl_under or cover_head with slight timing variation (0.8 to 1.3 s); the teacher walks calmly. Obj: desks shift. VFX: ceiling dust. Audio: a calm teacher voice, small giggles quieted. UI: the class time and a “calm and orderly” meter. Time: 12 s.
28. Heat Wave Actions
H1. Drink water and ORS. Trigger: tap the water jug. Cam: a medium close shot. Char: pour_drink, drink (a sip, then a longer sip). Obj: water pours into a glass with a believable stream; the level drops as the character drinks. VFX: a small refreshed glow on the character. Audio: pouring and gulping. UI: the hydration drop meter fills; a note “Sip regularly through the day.” Time: 3 s.
H2. Move to the shade. Trigger: tap the shaded area. Cam: a follow cam with a slight upward tilt toward the shade. Char: walk (slower), wipe_brow. Obj: shade edges on the ground with crisp shadow lines. VFX: the heat haze fades as the character crosses into shade; the color grade cools. Audio: the cicada drone softens, a breeze. UI: the temperature gauge falls. Time: 5 s.
H3. Cool down with a wet cloth. Trigger: drag the cloth to the water, then to the neck. Cam: close-up. Char: wet_cloth_neck, relief_sigh. Obj: the cloth darkens as it gets wet. VFX: droplets, a cooling shimmer. Audio: a splash, a sigh. UI: the temperature meter drops a step. Time: 4 s.
H4. Check on an elderly neighbor. Trigger: tap Chacha Rafiq’s door. Cam: a medium dolly-in. Char: door_knock, then give_drink, fan_for (the character fans him with a folded paper). Obj: a folded newspaper flutters. VFX: warm sunlight through the window, floating dust. Audio: a creaky fan, quiet conversation. UI: Cared score ticks and a “signs to watch for” card appears. Time: 8 s.
H5. Recognize when to get help. Trigger: a neighbor shows signs of heat illness. Cam: a gentle, respectful medium shot. Char: the neighbor does sit_exhausted (sits against the wall, slow breathing), the player’s character does kneel_check, wave_big to call others, phone_call. Obj: a shade cloth is held up. VFX: a pale warm light. Audio: soft breathing, a calm voice. UI: a card “Move to a cool place, give cool water if the person is awake, and call for medical help. Check official guidance.” Time: 8 s.
H6. Never leave a child in a parked car (explainer). Trigger: play the animated lesson. Cam: a slow, calm top-down view of a parked car, then a thermometer overlay. Char: none (no child in danger is shown; a toy teddy bear sits in the back seat). Obj: a cartoon thermometer rises with a smooth ease while a clock runs. VFX: shimmering heat inside the cabin. Audio: a soft tick. UI: a clear card “A parked car heats up very quickly. Never leave a child or pet inside.” Time: 6 s.
29. House Fire Actions
Fi1. Test the smoke alarm. Trigger: tap the alarm. Cam: an upward look at the ceiling. Char: reach_up and a press with a finger. Obj: the alarm light blinks. VFX: a visible sound ring pulse. Audio: a loud beep. UI: a tick on the safety checklist. Time: 3 s.
Fi2. Walk the escape plan. Trigger: tap “Practice”. Cam: a top-down plan view with a glowing path. Char: each family member walk the route to the meeting point; Hamza runs ahead and is called back. Obj: two exits are labeled. VFX: the path pulses. Audio: footsteps, a kindly voice. UI: a timer for the practice. Time: 10 s.
Fi3. Feel the door. Trigger: tap the door. Cam: a close-up of the hand and door. Char: door_touch (the back of the hand to the door, 1 s). Obj: a small thermal meter appears (cool, warm, hot). VFX: a heat shimmer at the door crack if hot. Audio: a faint crackle behind the door. UI: “Hot door? Use another way out.” Time: 3 s.
Fi4. Get low and go. Trigger: press the crouch button in smoke. Cam: lowers 1.0 m and tilts to show clear air near the floor. Char: crouch_walk or crawl (0.5 m/s). Obj: the smoke layer is visible above, the floor level is clearer. VFX: the smoke layer thickens above, the player’s screen blur is lower near the floor. Audio: muffled alarm, steady breathing, a cough layer that stops when low. UI: a visibility meter that improves when low. Time: 8 s.
Fi5. Close doors behind you. Trigger: tap the door while leaving. Cam: a back-over-the-shoulder shot. Char: close_door (a gentle, firm push). Obj: the door shuts and the smoke slows behind it (the smoke density drops on this side). VFX: smoke curls stop at the door gap. Audio: a latch click, muffled crackling. UI: a note “Closing doors slows smoke and flames.” Time: 2 s.
Fi6. Get out and call from outside. Trigger: leave through the exit. Cam: a pull-back as the family exits into the night air. Char: run for the final steps, phone_call at the meeting point, embrace. Obj: the house glows behind them. VFX: the warm glow of the lit window, cool night air, a smoke plume rising far away. Audio: the alarm fades, night sounds return, sirens in the distance (generic). UI: head count tick and a script card for calling emergency services. Time: 10 s.
Fi7. Stop, drop and roll (drill). Trigger: choose the drill. Cam: a medium side view. Char: stop_drop_roll (stop, drop to the floor, cover the face, roll side to side, 3 rolls). Obj: a rubber-stamp “practice” mat marks the safe zone. VFX: none (no flames near the character). Audio: a calm voice counting. UI: the steps lit one by one. Time: 8 s.
Fi8. Gas cylinder safety. Trigger: tap the cylinder valve (only available if it is safe). Cam: a close-up. Char: turn_valve. Obj: the valve knob rotates clockwise with resistance. VFX: none. Audio: a quiet metallic twist. UI: a card “If you smell gas or there is a fire, leave first. Close the valve only if it is safe to do so.” Time: 3 s.
30. Landslide, Smog and Cold Wave Actions
L1. Spot the warning signs. Trigger: tap three hotspots on the slope. Cam: a slow pan across the hillside. Char: look_up_slope, point. Obj: a new crack, a tilted pole, a muddy stream. VFX: each hotspot pulses when found. Audio: a light patter of stones, the sound of a stream. UI: a sign counter (0/3). Time: 8 s.
L2. Move away from the slide path. Trigger: drag the family to the green zone to the side of the slope (not down the path). Cam: a wide shot from the opposite hill. Char: run_side (sideways away from the debris path). Obj: rocks start to roll. VFX: a dust cloud, instanced rocks bounce down the slope. Audio: rumble and bounce sounds, then silence. UI: a safe zone indicator. Time: 8 s.
L3. Turn back at the debris road. Trigger: choose “Do not cross”. Cam: a medium wide shot. Char: hand_stop, turn_around. Obj: debris blocks the road with a small stream of mud. VFX: ongoing small dust slides. Audio: a trickle of stones. UI: a card about rerouting and reporting the hazard. Time: 4 s.
S1. Check the air quality. Trigger: open the app. Cam: close-up of a phone. Char: phone_read. Obj: a gauge arc fills to an orange or red zone. VFX: the background haze matches the color. Audio: a soft chime. UI: advice per level. Time: 3 s.
S2. Put on a mask properly. Trigger: drag the mask to the face. Cam: a front close-up. Char: put_on_mask (loops over the ears, a pinch of the nose strip, a pull under the chin). Obj: the mask conforms to the face. VFX: a small “fit check” green ring. Audio: a soft rustle. UI: a card about fit and replacement. Time: 4 s.
S3. Seal the room. Trigger: tap windows and gaps. Cam: a slow pan. Char: close_window, place_towel at the door gap. Obj: window sashes close. VFX: haze particles stop crossing the opening. Audio: a window thunk. UI: an indoor air meter improves slightly. Time: 6 s.
S4. Help Hamza with his inhaler. Trigger: drag the inhaler to Hamza. Cam: a gentle medium shot. Char: inhaler (Hamza breathes in slowly, holds, exhales), the caregiver kneels at eye level. Obj: the inhaler puffs a tiny mist. VFX: a calm light halo. Audio: a soft breathing and puff. UI: a card “Use medicine as prescribed. If breathing trouble continues, seek medical help.” Time: 6 s.
Co1. Layer up. Trigger: drag clothes onto a character. Cam: a close shot. Char: put_on_jacket, wrap_scarf. Obj: cloth simulation on the scarf end, a sway. VFX: breath vapor appears, then reduces as the character warms. Audio: a rustle. UI: a warmth bar. Time: 4 s.
Co2. Ventilate the heater. Trigger: tap the vent and the window. Cam: a medium shot of the room. Char: open_window slightly. Obj: a small draft arrow of fresh air enters, a stale-air haze leaves through the vent (a stylized colored haze for the idea of carbon monoxide). VFX: a gentle color shift in the room. Audio: a soft airflow. UI: a card “Never run a gas or coal heater in a closed room. Keep air flowing.” Time: 5 s.
Co3. Check on a neighbor in the cold. Trigger: tap the door. Cam: a follow shot. Char: walk (hunched, wrapped up), door_knock, give_drink (a warm cup). Obj: steam from the cup. VFX: breath vapor. Audio: crunching snow. UI: Cared tick. Time: 6 s.
31. Neighborhood, Home Hazard Hunt, Myth vs Fact and Family Plan Actions
N1. Share a warning with the street. Trigger: tap the loudspeaker or the phone group. Cam: a rising crane shot over the street. Char: shout_warning (hands cupped) or phone_read for messages. Obj: ripple rings spread from the character, and nearby people turn their heads and begin moving. VFX: light rings propagate across the neighborhood like a map ping. Audio: a clear voice and distant responses. UI: the “people reached” counter climbs. Time: 6 s.
N2. Guide children to the shelter. Trigger: drag a line of kids to the shelter. Cam: a low follow cam. Char: kids in a chain (instanced) holding a rope, the guide at the front with lead_walk. Obj: the rope pulls taut and loops. VFX: raindrops on umbrellas. Audio: small footsteps, kids counting. UI: a head-count tick. Time: 10 s.
HH1. Secure the tall cupboard to the wall. Trigger: tap the cupboard, choose “Fix”. Cam: a push-in on the cupboard top. Char: lift_heavy, ladder_climb, drill_wall. Obj: a metal bracket mounts; the cupboard wobble test now shows it steady. VFX: a spark-free drilling dust puff. Audio: drill sound (short), a click. UI: the hazard marker turns green. Time: 6 s.
HH2. Clear the blocked exit. Trigger: drag boxes away from the door. Cam: a high angle. Char: lift_box, place_item. Obj: boxes slide, then stack neatly. VFX: dust motes. Audio: scrapes, thuds. UI: the exit path turns solid green. Time: 5 s.
HH3. Install a smoke alarm. Trigger: drag the alarm to the ceiling. Cam: a low-angle upward view. Char: ladder_climb, reach_up, screw_in. Obj: the alarm is mounted with a slight twist-lock. VFX: a blinking test light. Audio: a short test beep. UI: the hazard marker turns green. Time: 6 s.
HH4. Store heavy items low and medicines high. Trigger: drag items between shelves. Cam: a close view of the shelves. Char: lift_box, place_item. Obj: items settle. VFX: soft glow on the right shelf. Audio: thuds. UI: ticks. Time: 5 s.
M1. Myth vs Fact swipe. Trigger: swipe a card right (fact) or left (myth). Cam: fixed. Char: the guide character reacts (nod, shake_head). Obj: the card flies off with a rotation (up to 12 degrees) and a stamp slams on it (FACT or MYTH). VFX: a small burst of confetti for a correct swipe, a soft pulse for an incorrect one. Audio: a stamp thud, a chime. UI: a kind explanation card appears. Time: 3 s per card.
P1. Family Plan card fill-in. Trigger: fill the fields. Cam: a top-down view of the card. Char: none. Obj: handwriting appears stroke by stroke (a handwriting font revealed with a mask), checkboxes tick with a tiny pen scratch, and the card tilts slightly as you hover. VFX: a paper shadow. Audio: pen scratches. UI: the card completeness ring. Time: continuous.
P2. Print or download the card. Trigger: tap Download. Cam: a centered view. Obj: the card folds, slides into a folder with a stamp, and flies off as a PNG. VFX: a small sparkle. Audio: a stamp and a whoosh. UI: a “Share it with your family” button. Time: 2 s.
PART C: EVERY ASSET AND EVERY PROMPT
32. How to Use This Section (and the 3D Asset Pipeline)
Three ways to get 3D models (use a mix):
1.  AI 3D generators (text-to-3D or image-to-3D services). Best for props, houses and characters. Always check the service’s license terms for commercial and public use before publishing.
2.  Free CC0 libraries (for example the Kenney and Quaternius asset collections, which publish many low-poly models under permissive licenses). Check the license on every download and keep a credits file. These are the fastest way to fill the world with trees, fences, furniture and vehicles.
3.  Blender (free) for assembling, fixing, baking lighting and exporting to glTF. Use it to merge parts, set pivots, check scale, and bake ambient occlusion.
Pipeline for every model:
1.  Generate or download. 2. Import to Blender. 3. Scale to real-world size (section 13). 4. Set the pivot (feet for characters, base center for props). 5. Reduce triangles to the budget. 6. Unwrap and bake ambient occlusion into the base color if needed. 7. Export as glTF binary (.glb) with a single material atlas where possible. 8. Optimize textures to WebP at 1024 px (or 512 px for small props). 9. Test in a glTF viewer. 10. Upload to the repo.
Triangle budgets: small props 300 to 2,000; furniture 1,000 to 5,000; vehicles 5,000 to 12,000; houses 8,000 to 25,000; characters 8,000 to 12,000; hero set pieces (a bridge, a school) up to 40,000; a full scene in view under 250,000.
Safety rules for assets:
• All people, places, signs and vehicles are fictional. No real logos, brands, flags, emergency-service insignia or uniforms that copy real agencies.
• No gore: no injuries, no bodies, no blood, no distressed faces beyond mild worry.
• Text inside images is only allowed where stated. UI text is drawn by code so it can be translated later.
• Name files in lowercase with underscores, exactly as listed.
STYLE BLOCK (for image prompts and 3D generator style hints)
Stylized semi-realistic 3D game art, soft global illumination, painterly PBR textures with gentle hand-painted details, warm lived-in South Asian atmosphere, slightly rounded friendly proportions, clean silhouettes, readable at small sizes, no text, no watermark, no real logos, no gore.
3D PROMPT TEMPLATE
Low-poly stylized 3D game asset of [OBJECT]. Game-ready, clean topology, [TRIANGLE TARGET] triangles, one material atlas texture with painterly PBR look, real-world scale [SIZE], neutral pose or default state, centered at the base, no ground plane, no text, no logos.
33. Environments (Modular Kits and Scenes)
Build each hazard scene from a kit of reusable pieces so that the same assets power many scenes.
33.1 Village kit (river flood, cold wave, landslide village)
• env_house_mudbrick_a/b/c.glb: a single-story mud-brick house with a flat roof and a small courtyard (three variants with different roof lines and door colors). “A traditional mud-brick village house with a flat roof, a wooden door, a small courtyard wall, a clay water pot, 12,000 triangles.”
• env_house_concrete_a/b.glb: a two-story concrete-and-plaster village house with an outdoor staircase.
• env_courtyard_set.glb: a rope bed (charpai), a clay stove, a water hand pump, a storage drum, a wash line.
• env_shop_small.glb: a small village general store with a shutter and a hanging signboard (blank).
• env_school_building.glb: a long single-story school with a veranda and a flagpole (generic fictional flag), also used as a shelter.
• env_community_hall.glb: a simple raised community shelter.
• env_embankment_segment.glb (straight, corner, ramp): an earth embankment with grass and a gravel path (the “higher ground”).
• env_bridge_small.glb: a short concrete bridge with railings.
• env_river_terrain.glb: the river basin terrain with a baked depth map (depth_river.webp) and a baked flow map (flow_river.webp).
• env_field_tiles.glb: crop-field patches (wheat green, mustard yellow, bare soil).
• env_trees_pack.glb: neem, banyan, date palm, eucalyptus, and bushes (instanced).
• env_fence_pack.glb, env_haystack.glb, env_cart.glb, env_boat_wooden.glb.
33.2 City kit (urban flood, heat wave, smog, fire exterior)
• env_street_straight.glb, env_street_corner.glb, env_street_t.glb, env_underpass.glb (a road dipping under an overpass, with a drain at the bottom), env_footbridge.glb.
• env_building_a to env_building_f.glb: 3 to 6-story apartment and shop buildings with balconies, signboards (blank), AC units and hanging cables.
• env_electric_pole.glb (with cables, instanced along streets), env_transformer.glb, env_streetlight.glb.
• env_shop_row.glb, env_market_stall.glb, env_bus_stop.glb, env_water_tank_roof.glb.
• Vehicles: veh_rickshaw.glb, veh_motorbike.glb, veh_car_small.glb, veh_bus.glb, veh_pickup.glb, veh_rescue_boat.glb (generic markings), veh_helicopter.glb (generic markings), veh_water_tanker.glb.
• City props: manhole cover (open and closed), drain grates, trash piles, banners (blank), umbrellas, shop shutters.
33.3 Interior kit (earthquake, fire, smog, cold, hazard hunt)
• House shell (modular): int_house_two_story.glb (living room, kitchen, two bedrooms, a staircase, a roof terrace) with separate meshes for walls so they can fade when blocking the camera.
• Living room set: sofa, low table, a tall wooden cupboard (the hero hazard), shelves with books, a framed picture, a ceiling fan, a lamp, a TV on a stand, a wall clock, windows with curtains, a rug.
• Kitchen set: counter, stove with a gas cylinder, a pressure cooker, a pot, shelves with dishes and glasses, a fridge, a water filter.
• Bedroom set: a bed, a wardrobe, a side table, a baby cot.
• Safety items: prop_smoke_alarm.glb, prop_fire_extinguisher.glb, prop_torch.glb, prop_first_aid_kit.glb, prop_wall_bracket.glb, prop_ladder.glb, prop_drill.glb.
• Classroom: int_classroom.glb with 30 desks (instanced), a blackboard, a teacher’s desk.
• Winter set: a gas heater, a coal stove, quilts, a woolen shawl, a thermos, windows with frost.
33.4 Mountain kit (landslide, cold wave)
• env_mountain_road_segment.glb (straight, bend), env_slope_terrain.glb (a steep hillside with a vertex-displacement mask), env_rocks_pack.glb (4 rock sizes for instancing), env_pine_trees.glb, env_stone_wall.glb, env_roadside_sign.glb (blank), env_stream.glb, env_hill_village.glb.
33.5 Scene composition prompts (for a master reference image per scene)
Generate a reference image per scene to guide the layout and lighting: “[STYLE BLOCK] A stylized 3D game scene of [DESCRIPTION], isometric three-quarter camera, golden hour lighting, no text.”
• scene_flood_village: a riverside village at dusk, the river rising near the fields, a long embankment with a school shelter on higher ground, a family walking with bags.
• scene_urban_flood: a narrow city street in monsoon with an underpass, a flooded lane, poles and shops.
• scene_earthquake_home: a two-story home cutaway with a living room and kitchen, a tall cupboard, family members.
• scene_heat_city: a sun-drenched city street with a shaded courtyard, haze, a water seller, a bus stop.
• scene_fire_home: a home at night with a warm glow, a hallway filling with smoke from the kitchen, two exits.
• scene_landslide_road: a mountain highway under a rain-soaked slope with small cracks and a village below.
• scene_smog_city: a winter city in brown-gray haze with a school and a park.
• scene_cold_home: a mountain home in snow with a lit window and a gas heater.
34. Props and Go-Bag Items (Models and Icons)
Go-bag items (3D model plus a 256 px icon each): water bottles, oral rehydration salts packet, torch, spare batteries, battery-powered radio, power bank, phone charger cable, first-aid kit, personal medicines box, inhaler, documents in a clear waterproof bag, copies of important papers, cash pouch, dry food (biscuits, dates, nuts), blanket, spare clothes, whistle, face masks, hand sanitizer, soap, baby supplies (milk bottle, diapers), a sturdy backpack, a notebook and pen, a family photo (for identification), a small toy for the child. Trap items (to teach choices): a decorative vase, a heavy brass lamp, an open flame candle (flammable risk), a big TV, perishable cooked food, a second heavy pot.
Prompt: “Low-poly stylized 3D game prop of [ITEM], 500 to 1,500 triangles, one painterly texture, clean silhouette, centered, no text.”
Hazard props: open manhole (safe, shown with a hazard ring), electric pole base in water, a cracked wall segment, a tilted utility pole, a leaning tree, falling books, a plate set, a hanging lamp, a ceiling fan, pictures in frames, a gas cylinder with a valve, a door with a handle (for the heat test), a smoke layer card, a thermometer, a river gauge post with markings (digits drawn by code), a rescue rope, a life jacket, an umbrella set.
Props used by actions: water jug, glass, ORS packet, wet cloth, folded newspaper fan, pot and stove, a bracket and drill, a ladder, boxes, a motorbike ramp, goats and a buffalo (animated, 4,000 triangles each), chicken, cat Mitho (6,000 triangles, rigged), a smoke alarm, a mask, an inhaler, a heater, a scarf, a jacket, a megaphone, a rope for the child chain, a school bell.
35. Characters (3D, Rigged)
All characters share one humanoid skeleton (section 15). Generate each from an image-to-3D tool using a front and side concept image, then rig and retarget animation (section 36).
Concept image prompt: “[STYLE BLOCK] Character turnaround sheet (front, side, back) of [CHARACTER], neutral A-pose, plain background, full body, consistent proportions.”
• char_tariq (Abbu): “A friendly man in his 40s with a short beard, a checked shirt, trousers, sturdy shoes, a driver’s cap, broad shoulders.”
• char_nasreen (Ammi): “A warm woman in her late 30s in a kurta with a light scarf (dupatta), practical sandals, a leather folder in hand, organized and calm.”
• char_dadi: “An elderly woman with silver hair in a bun under a shawl, a cotton outfit, a wooden cane, kind eyes.”
• char_sana (16): “A teen girl with a braid, jeans and a long kurta, a backpack, a phone in hand.”
• char_hamza (8): “An 8-year-old boy in a school uniform shirt and shorts, curious expression, a small backpack.” (Rig scale 0.72.)
• char_zoya (baby): “A baby wrapped in a soft blanket.” (Carried, simple rig or baked animation only.)
• char_rafiq (Chacha Rafiq): “An elderly shopkeeper with a white mustache, a woolen cap and a waistcoat.”
• char_shehnaz (Baji Shehnaz): “A nurse in her 40s in a simple uniform with a cardigan and a small medical bag (no real agency insignia).”
• char_khan_family: a father, a mother and a child using a wheelchair with a cheerful face.
• char_teacher: a school teacher in a shirt and trousers with a whistle.
• char_guide (Guide, “Tayyar Bhai”): a calm friendly character with a bright vest and a clipboard who gives hints (this is the voice of the game, and the guide appears as a translucent hologram-like helper in some scenes).
• char_kid_pack: 6 child variants (instanced).
• char_crowd_pack: 12 adult variants for background people using vertex animation textures (4 clips: idle, walk, wave, carry).
• Animals: goat, buffalo, chicken, cat.
Variants: each main character has two outfits (everyday and weather-appropriate) and a rain jacket or a winter shawl as extra layers.
36. Animation Clip Library
Export all clips in a single animation library applied to the shared skeleton (retargeted from motion-capture libraries or authored). Use the exact clip names below (they match the Action Motion Catalog). Loop clips are marked (L). Durations are for the base speed.
Locomotion and basics: idle (L, 4 s), idle_breathe (additive, L, 4 s), blink (additive, 0.15 s), walk (L, 1.05 s), run (L, 0.7 s), crouch_walk (L, 1.2 s), crawl (L, 1.6 s), carry_walk (L, 1.3 s), help_walk (L, 1.6 s, paired clip), wade (L, 1.5 s), stumble (0.9 s), walk_stairs (L, 1.1 s), climb_slope (L, 1.3 s), run_side (L, 0.7 s), turn_around (1.0 s), step_back (0.7 s), lead_walk (L, 1.2 s), lead_animal (L, 1.3 s).
Communication: call_out (1.6 s), wave_big (1.4 s), point (1.0 s), nod (0.8 s), shake_head (0.9 s), hand_stop (1.0 s), shout_warning (1.8 s), look_at (1.0 s), look_around (2.0 s), look_up_slope (1.6 s), relief_sigh (2.0 s), embrace (2.4 s), phone_read (L, 3 s), phone_call (L, 4 s).
Interaction: door_knock (1.6 s), door_touch (1.2 s), close_door (1.0 s), open_window (1.4 s), close_window (1.4 s), push_switch (1.2 s), check_floor (1.4 s), pick_item (1.0 s), place_item (1.0 s), reach_up (1.2 s), lift_box (1.4 s), lift_heavy (1.8 s), push_bike (L, 1.4 s), pick_up_child (1.1 s), give_drink (1.8 s), pour_drink (2.0 s), drink (2.4 s), stir_pot (L, 1.6 s), turn_valve (1.6 s), place_towel (1.5 s), ladder_climb (L, 1.2 s), drill_wall (L, 2.0 s), screw_in (L, 1.5 s), put_on_mask (2.4 s), put_on_jacket (2.8 s), wrap_scarf (2.0 s), inhaler (4.0 s), wet_cloth_neck (2.4 s), fan_for (L, 2.0 s), fan_self (L, 1.2 s), wipe_brow (1.4 s), sniff_air (1.4 s).
Safety poses: drop_kneel (0.9 s), crawl_under (1.0 s), cover_head (1.0 s), hold_on (L, 2.0 s), protect_head (L, 2.0 s), stand_up_slow (1.6 s), stop_drop_roll (7 s), kneel_check (1.8 s), sit_exhausted (L, 4 s).
Additive layers: cough (1.2 s), pant (L, 1.6 s), shiver (L, 0.6 s).
Animal clips: goat_walk, goat_idle, buffalo_walk, cat_run, cat_hide, cat_idle.
How to author or source them: use a motion library with a humanoid auto-rig service (the pipeline in section 32), pick the closest base motion for each clip (walks, runs, crouches, lifts, door and phone motions all exist in standard libraries), retarget them to the shared rig, trim to the durations above, and loop-clean the loops. For the few custom ones (stop_drop_roll, inhaler, drill_wall, wet_cloth_neck, help_walk, hold_on) build them in Blender by editing the closest base clip. Child and elder variants reuse clips with a speed and amplitude scale (elders 0.6x speed, children 1.1x).
37. Effects Textures and Sprite Sheets
All are tileable or sprite sheets, generated as images and cleaned. Prompt pattern: “[STYLE BLOCK] [EFFECT] sprite, soft edges, transparent background, no text.”
• fx_flame_flipbook.webp (2048 x 2048, 8 x 8 frames) and fx_flame_small_flipbook.webp: a stylized orange flame, looping, 24 fps.
• fx_smoke_puff_a/b/c.webp (512 px): soft gray smoke puffs. fx_smoke_layer_noise.webp: a tileable soft cloud noise for the ceiling smoke.
• fx_dust_puff_a/b.webp, fx_dust_mote.webp, fx_debris_chips.webp.
• fx_spark.webp, fx_ember.webp, fx_glow_soft.webp, fx_light_cone.webp.
• fx_rain_streak.webp, fx_rain_layer_far.webp (tileable), fx_splash_ring.webp (4 frames), fx_splash_burst.webp (6 frames), fx_ripple_ring.webp, fx_droplet_glass.webp, fx_drip.webp.
• fx_water_normal_a/b.webp (tileable normal maps), fx_foam_noise.webp, fx_water_caustics.webp, fx_flow_template.webp, depth_<scene>.webp and flow_<scene>.webp per level (painted from a top-down map).
• fx_snow_flake.webp, fx_breath_vapor.webp (4 frames), fx_frost_edge.webp (a screen-edge overlay), fx_ice_crystals.webp.
• fx_heat_noise.webp (a tileable noise map for heat distortion), fx_sun_glare.webp, fx_mirage_patch.webp.
• fx_mist_noise.webp, fx_smog_particle.webp.
• fx_crack_a/b/c.webp (wall crack decals), fx_mud_decal.webp, fx_wet_decal.webp.
• fx_confetti.webp (a tiny gentle set), fx_sparkle_green.webp, fx_ring_safe.webp, fx_ring_hazard.webp, fx_arrow_path.webp.
• Skies: sky_golden.webp, sky_noon.webp, sky_dusk.webp, sky_night.webp, sky_storm.webp, sky_smog.webp, sky_dawn.webp (2048 x 1024 equirectangular).
• Seamless materials (1024 px): mud brick, plaster (clean and stained), concrete, wet concrete, tile floor, wood planks, wood furniture, fabric (rug, blanket, cotton), metal sheet, rust, asphalt, dirt road, gravel, grass, wheat, mud, snow, rock cliff, rope bed weave.
38. Interface and 2D Assets
• Brand: logo_tayyar.webp (1600 x 800, transparent): “Logo for TAYYAR, a friendly bold rounded wordmark with a small lantern or umbrella shape inside the first letter, calm teal and warm amber, a subtle river wave beneath.” (The only image that may contain text.) logo_mark.webp, favicon.png (512), og_image.png (1200 x 630), loading_art.webp.
• Panels and frames: ui_panel_card.webp (rounded paper card with a soft shadow), ui_panel_alert.webp (an alert banner frame in 4 color levels), ui_panel_phone.webp (a phone mockup frame), ui_frame_family_card.webp (printable card border).
• Buttons: ui_button_primary.webp, ui_button_secondary.webp, ui_button_danger_soft.webp, ui_button_disabled.webp (600 x 180).
• Icon sheet (ui_icons.webp, 2048 x 1024, 8 x 4 grid): home, water drop, flame, wave, thermometer, wind, mountain, snowflake, mask, bag, first aid, torch, radio, phone, map pin, family, heart, star, check, cross, warning, info, shield, clock, sound on, sound off, pause, calm mode, settings, share, print, certificate.
• Hazard icons (hazard_icons.webp, 8 icons): river flood, urban flood, earthquake, heat wave, fire, landslide, smog, cold wave.
• Go-bag item icons: one 256 px icon for each item in section 34.
• Meters: ui_meter_readiness.webp (a ring gauge frame), ui_meter_hydration.webp, ui_meter_temperature.webp, ui_meter_gauge_river.webp (the river gauge face), ui_meter_aqi.webp (a color arc), ui_meter_warmth.webp.
• Cards: card_myth.webp and card_fact.webp (swipe cards, 900 x 1200), stamp_myth.webp, stamp_fact.webp, card_learn_frame.webp.
• Family Emergency Card: family_card_bg.webp (1080 x 1527, A-series proportion, a clean paper background with sections: meeting points, contacts, medical needs, routes, go-bag checklist, with empty lines; all text drawn by code).
• Certificate: cert_frame.webp (2400 x 1700, ornate border, empty center) and badge_sheet.webp (2048 x 1024, 8 x 4 grid, 30 achievement badges: Go-Bag Pro, Drop Cover Hold, Low and Slow, Shade Seeker, Good Neighbor, Myth Buster, Alert Master, and so on).
• Share cards: share_card_bg.webp (1080 x 1350) with a calm gradient and space for the Readiness Score.
• Landing page extras: landing_dome_*.webp (8 glass dome thumbnails rendered from the 3D scenes), landing_family_group.webp, landing_hero_fallback.webp (a still of the hero scene for slow devices).
39. Audio Prompts
Export as MP3 (128 kbps for music and ambience, 96 kbps for SFX). All music is instrumental and original. Alarm-like sounds are generic and must not imitate any real emergency service siren.
39.1 Ambience (30 to 60 second loops)
amb_village_calm (birds, a distant dog, a breeze), amb_river_calm, amb_river_flood (a heavy roar), amb_rain_light, amb_rain_heavy, amb_rain_on_tin_roof, amb_thunder_distant (one-shot set of 4), amb_city_day, amb_city_flood (muffled traffic, rain, honks), amb_home_quiet (clock, fan hum), amb_home_night, amb_heat_cicadas, amb_heat_city, amb_fire_crackle, amb_smoke_muffled, amb_wind_mountain, amb_slope_creak, amb_smog_city (dull and muffled), amb_winter_wind, amb_snow_quiet, amb_shelter_murmur (a calm crowd in a hall), amb_school_class.
39.2 Adaptive music stems (each about 60 seconds, same tempo and key so they layer)
1.  music_calm: “Warm, gentle instrumental with a soft pad, light plucked strings and a quiet flute, hopeful and spacious, 80 BPM, key of D major.”
2.  music_tension: “A low sustained drone with pulsing soft percussion and a slow rising string tremolo, restrained and not scary, 80 BPM, D minor-compatible.”
3.  music_safety: “A tender, uplifting melodic phrase with piano and strings, emotional relief, 80 BPM, D major.”
4.  music_title: “Cinematic, warm, slightly bittersweet theme with strings, a soft rubab and hand drum, building to hope, 75 BPM.”
5.  music_results: “Bright, gentle celebratory piece with plucked strings and light percussion, 100 BPM, 20 seconds.”
39.3 Sound effects
Water and weather: sfx_water_lap, sfx_wade_step (4), sfx_splash_small, sfx_splash_large, sfx_water_rising_swell, sfx_rain_on_umbrella, sfx_thunder_close, sfx_wind_gust, sfx_drip.
Earthquake: sfx_rumble_low, sfx_rumble_build, sfx_shake_peak, sfx_shake_decay, sfx_rattle_cup, sfx_books_fall, sfx_picture_swing, sfx_glass_soft_break, sfx_cupboard_creak, sfx_dust_fall, sfx_ceiling_creak, sfx_aftershock_tremor.
Fire and smoke: sfx_smoke_alarm_beep, sfx_alarm_test, sfx_fire_crackle_small, sfx_whoosh_flame_soft, sfx_door_creak, sfx_door_latch, sfx_cough_soft, sfx_valve_turn.
People and home: sfx_footstep_tile (4), sfx_footstep_wood (4), sfx_footstep_mud (4), sfx_footstep_gravel (4), sfx_footstep_stairs (4), sfx_cane_tap, sfx_knock (3), sfx_zip_bag, sfx_plastic_rustle, sfx_water_pour, sfx_drink_gulp, sfx_pot_boil, sfx_stove_click, sfx_switch_clunk, sfx_phone_chime, sfx_phone_dial, sfx_drill_short, sfx_ladder_step, sfx_mask_strap, sfx_inhaler_puff, sfx_jacket_rustle, sfx_baby_coo, sfx_child_laugh, sfx_cat_meow, sfx_goat_bleat (3).
UI: sfx_ui_click, sfx_ui_hover, sfx_item_pick, sfx_item_drop, sfx_wrong_soft, sfx_correct_chime, sfx_stamp_fact, sfx_stamp_myth, sfx_tick_check, sfx_card_flip, sfx_paper_fold, sfx_score_count, sfx_badge_unlock, sfx_safe_zone_enter, sfx_hint_ping.
39.4 Voice (optional, strongly recommended for the guide)
Guide voice prompt: “A calm, warm, reassuring South Asian voice, mid-30s, clear and unhurried, slightly smiling, speaks plain English with gentle emphasis.” Short lines for hints and feedback (about 120 lines in Tier 2): “Take a breath. Let’s look at the gauge together.” / “Good choice. Keep low and keep moving.” / “Let’s pause and see a safer way.” Family voices: short phrases (“Ammi, I’m here!”, “I have the bag.”). All lines have subtitles. Do not include any real phone numbers or agency names in the voice lines.
40. Asset Counts and Tiers
• Tier 1 (MVP): the village kit (about 25 models), the interior kit (about 30 models), 3 hazard scenes, 8 character models (the family plus guide), about 40 animation clips, 24 go-bag models and icons, key effects (water, flame, smoke, rain, dust, heat), 6 skies, 15 materials, interface and cards, 10 ambience beds, 3 music stems, 50 SFX.
• Tier 2 (Full): everything in this section: about 520 files (3D about 190, images about 230, audio about 100).
• Tier 3: more locations and languages, extra animal and crowd variants, a full voice track.
PART D: ARCHITECTURE, DATA, REPO, VERIFICATION, QA AND LAUNCH
41. Technical Stack and Libraries
Stack: a single index.html with CSS and vanilla JavaScript. Libraries are loaded as plain script tags from the CDN, pinned to exact versions:
• Three.js https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js
• GLTFLoader https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/loaders/GLTFLoader.js
• Post-processing (EffectComposer, RenderPass, ShaderPass, UnrealBloomPass, CopyShader, LuminosityHighPassShader) from the same package’s examples/js/postprocessing and examples/js/shaders folders.
• Optional: GSAP for UI timelines (pinned version from cdnjs).
If a library fails to load, the game falls back to Lite mode (2.5D images). No backend, no accounts, no analytics that send data.
Suggested repository layout:
Tayyar/
  README.md
  index.html                 (the complete game)
  data/
    hazards/                 (h01_river_flood.json ... h08_cold_wave.json)
    story.json               (chapters and the Rashid family arcs)
    gobag_items.json
    hazard_hunt.json
    myths.json
    alerts.json
    glossary.json
    learn_cards.json
    achievements.json
    sources.json             (official sources list with dates)
    manifest.json
  assets/
    models/    env/  interiors/  props/  characters/  animals/  vehicles/
    anims/     (clip library .glb)
    textures/  materials/  skies/  fx/  decals/
    ui/        icons/  cards/  brand/  lite/ (fallback stills)
    audio/     ambience/  music/  sfx/  voice/
42. Engine Modules
Loader (manifest, progress, caching, retry with the backup CDN), Scene (scene graph, kits, LOD), Camera (rigs, springs, trauma shake), Anim (mixer, state machine, layers, sockets), Water (shader, flow, level curves, buoyancy), Fire (flipbooks, smoke layer), Quake (shake timeline, props), Weather (rain, snow, haze, fog), FX (particles, decals, post), Interact (raycast, drag, hold, hotspots), Script (the scenario timeline runner), Score (readiness), Story (chapters), Audio (spatial, adaptive stems, ducking), UI (DOM panels), Save (passport code), Export (Family Card, certificate, share cards on canvas), Lite (2.5D fallback), Debug (?debug=1 panel).
43. Scenario Scripts (Data Format)
Each hazard is a JSON timeline the Script module runs, so new hazards are data.
{ "id": "h01_river_flood", "title": "River Flood", "verifiedOn": "YYYY-MM-DD",
  "sources": ["official source name"],
  "scene": "scene_flood_village", "timeOfDay": "dusk", "weather": "rain_heavy",
  "difficulty": { "calm": { "timers": false, "shake": 0.4 },
                  "standard": { "timers": true }, "challenge": { "extraTwists": true } },
  "phases": [
    { "id": "prepare", "type": "free", "tasks": ["gobag", "docs_up", "main_power"] },
    { "id": "warning", "type": "alert", "alert": "a_flood_orange" },
    { "id": "event", "type": "timeline", "steps": [
      { "t": 0,  "do": "water.level", "to": 0.4, "over": 40 },
      { "t": 5,  "do": "audio.tension", "to": 0.4, "over": 10 },
      { "t": 12, "do": "prompt", "action": "F5_walk_high_ground", "required": true },
      { "t": 25, "do": "twist", "id": "blocked_path" },
      { "t": 40, "do": "water.level", "to": 1.1, "over": 60 } ] },
    { "id": "recovery", "type": "choices", "set": "r_flood_aftermath" } ],
  "scoring": { "prepared": 30, "informed": 20, "acted": 30, "cared": 10, "recovered": 10 } }
Action definitions (the Action Motion Catalog in Part B2) live in data/actions.json:
{ "id": "F5_walk_high_ground", "label": "Walk to higher ground",
  "cam": "follow_low", "clips": ["walk", "carry_walk", "help_walk"],
  "fx": ["rain", "splash_rings", "water_foam"], "audio": ["amb_rain_heavy", "tension+0.2"],
  "ui": ["path_arrow", "distance_bar"], "duration": 20,
  "safe": true, "score": { "acted": 8 }, "learn": "lc_flood_evac" }
Rules: every learn card and every tip has verifiedOn and sources. Timers apply only when timers is true. A step marked required waits for the player (never fails them by timeout in Calm Mode).
44. Scoring Logic
• Each action has score weights in the five categories. Wrong or unsafe choices award 0 in that category and trigger Pause and Learn (C9). The game never subtracts below zero and never ends in failure.
• Prepared (30): go-bag points (each important item up to 1.2 points, trap items 0 and a gentle note, weight bonus), hazard hunt fixes (1.5 points each), Family Plan completeness (6 points).
• Informed (20): Alert Reader correct decisions and Myth vs Fact correct answers.
• Acted (30): the hazard scenario actions marked safe, with a small bonus for finishing without a Pause and Learn.
• Cared (10): each helped person and neighbor.
• Recovered (10): aftermath choices.
• Overall: the sum, shown with an animated ring that fills with a spring. Ratings at 0 to 39 Getting Started, 40 to 64 Prepared, 65 to 84 Ready, 85 to 100 Tayyar Champion.
45. Saving and Sharing
• Passport code: a compact base64 string storing scores, completed chapters, family plan answers (only what the user types), achievements and settings (Calm Mode, sound). localStorage is used in try/catch as a convenience.
• Family Emergency Card: drawn on a canvas at 1080 x 1527 from the user’s inputs, with a clear “Fill in your local emergency numbers” blank. Downloaded as PNG.
• Certificate and share card: drawn on canvas with the Readiness Score and badge. Shared with the Web Share API, falling back to copy-link.
• Privacy: nothing is uploaded. All data stays on the device or inside the code the user copies.
46. Performance and Robustness
• Loading: the landing hero loads first (about 8 MB: the hero scene, logo and one music stem). Each hazard scene loads on demand (about 15 to 25 MB) with a progress screen showing tips while loading. Prefetch the next scene while the player reads the recovery screen.
• Memory: dispose of geometries, textures and materials when leaving a scene. Reuse instanced meshes. Cap texture sizes.
• Frame pacing: pause rendering when the tab is hidden; resume smoothly.
• Dynamic quality: automatic downgrade steps (pixel ratio, shadows, particle caps, post-processing) when frame time is high.
• Fallbacks: if a model fails to load, a simple colored primitive stands in so the scene still works. If audio fails, subtitles carry the story. If WebGL fails, Lite mode runs.
• Context loss: handle webglcontextlost and webglcontextrestored by reloading the scene.
47. Creating the GitHub Repo (Step by Step, No Command Line)
1.  Create the repo. Sign in to GitHub, click the + at the top right, choose New repository. Name it Tayyar. Set it to Public (so the game can load files without a login). Tick Add a README file. Click Create repository.
2.  Create the folders. Click Add file > Create new file, type a path with slashes in the name box (for example assets/models/env/.gitkeep), and commit. GitHub creates the folders automatically.
3.  Prepare the files before uploading.
    ◦ Export 3D models as .glb, keep each under 5 MB (GitHub’s browser upload limit is 25 MB per file and 100 files per upload, but small files load faster).
    ◦ Optimize glTF files with a free optimizer (a glTF compression tool or the Blender exporter’s compression options) and use WebP textures at 1024 px or smaller.
    ◦ Convert 2D images to WebP at quality 80. Keep masks and normal maps as PNG if quality requires.
    ◦ Audio as MP3 (96 to 128 kbps).
    ◦ File names: lowercase, underscores, no spaces or brackets.
4.  Upload in batches. Open the folder, click Add file > Upload files, drag up to about 30 files at a time (models are large), write a clear commit message, and click Commit changes. If an upload stalls, split it into smaller batches.
5.  Verify each upload. Open a file in GitHub, click Raw, and make sure it downloads or displays. The URL looks like https://raw.githubusercontent.com/Aijaz101/Tayyar/main/assets/models/env/env_house_mudbrick_a.glb.
6.  Set the base URL. The game uses one constant: const BASE = 'https://raw.githubusercontent.com/Aijaz101/Tayyar/main/', with a jsDelivr backup (https://cdn.jsdelivr.net/gh/Aijaz101/Tayyar@main/). Important: loading .glb files from another origin needs CORS headers. Both raw GitHub and jsDelivr send them, but test this early in your hosting platform.
7.  Optional GitHub Pages. Settings > Pages > branch main, root folder > Save. The game then also lives at https://aijaz101.github.io/Tayyar/, a reliable backup if a hosting platform blocks external model or audio files.
8.  Add README.md, data/manifest.json and data/sources.json.
README template
# Tayyar: Disaster-Ready Pakistan
A 3D preparedness game and toolkit for families: floods, earthquakes,
heat waves, fires, landslides, smog and cold waves.

Play: <your live link>
Built solo by Aijaz Shaikh with VibeFlow for the SkyCastle "For My People" hackathon.

Educational guide. Not an official service. Always follow the instructions
and warnings of the authorities in your area.

## Sources
See data/sources.json (official organizations and guidance used, with dates).

## Credits
Art, models and audio generated with AI tools or sourced from licensed libraries
and edited by the author. All characters are fictional. See CREDITS.md.
48. Content Verification Rules (Mandatory)
This project gives safety guidance. Nothing goes in without verification.
1.  Sources: base every instruction on official guidance (the national and provincial disaster management authorities, the national meteorological department, the national Red Crescent society, recognized emergency services) and on established international guidance (Red Cross and Red Crescent movement, the World Health Organization, recognized civil-protection agencies). Use at least two independent sources per instruction.
2.  Local differences: where guidance differs by region or building type (for example mud-brick versus reinforced buildings in an earthquake, or advice for river versus urban flooding), mark the item “depends on your area” and show the official source instead of one rule.
3.  No made-up numbers: no depths, distances, times, quantities or phone numbers unless verified. The Family Card uses blanks for emergency numbers.
4.  Record everything: each learn card, myth, tip and scoring rule carries verifiedOn, sources, and a reviewer name in your own records.
5.  Expert review: before launch, ask at least one qualified person (a disaster-management professional, a doctor or nurse for the heat, cold, smog and first-aid items, a firefighter for fire safety) to read the content. Fix everything they flag.
6.  Medical content: mention first aid only at a basic, widely accepted level and always add “seek medical help”. No dosage advice. The inhaler item is “use as prescribed by your doctor”.
7.  Correct myths kindly: explain why a myth is wrong without shaming the player.
8.  Review cycle: re-verify before launch and recheck during the voting period. Include a visible “Report an error” link (an email or form).
9.  Disclaimer everywhere it matters: the landing page, start screen, each export card, and the footer.
49. Writing Quotas and Templates
Quotas:
• Tier 1: 3 hazards, about 60 learn-card steps, 24 go-bag items with notes, 20 myths, 8 alert examples, 12 hazard-hunt items, 40 guide lines, 30 family and neighbor lines.
• Tier 2: 8 hazards, 160 learn-card steps, 36 items, 60 myths, 24 alert examples, 30 hunt items, 120 guide lines, 100 family lines, 30 achievements, the full Rashid story arc.
Learn card template:
HAZARD: river_flood
PHASE: before | during | after
STEP TITLE (3 to 6 words):
WHAT TO DO (1 to 2 short sentences, plain English):
WHY (1 sentence):
DEPENDS ON YOUR AREA? yes | no
VERIFIED ON / SOURCES:
Myth template:
MYTH: (the claim, as people say it)
FACT: (the correct statement)
WHY IT MATTERS: (1 sentence, kind)
VERIFIED ON / SOURCES:
Style rules: calm, specific, never alarmist; short sentences; every local term explained; no blaming; no jokes about suffering; light moments come only from family warmth.
50. Ethics, Safety and Care
• Content notice and Calm Mode at the start, Skip and Pause everywhere.
• No graphic harm: no bodies, blood or injured children; flames and water never touch characters.
• Respect for people who lived through disasters: no depiction of real events or named places of loss, no dramatized victims.
• No false assurance: the game never claims you are “safe” in real life because you finished it. It says “you have a plan, keep it updated”.
• Inclusion: characters of different ages and abilities, steps for people with limited mobility, medical needs and young children.
• No official impersonation: generic alert designs, no real agency logos, uniforms or branding.
• Privacy: no personal data collected or sent.
• Credit: note that art and audio were AI-assisted and edited, and credit any licensed libraries.
51. Quality Assurance
51.1 Functional
• Every hazard can be completed in all three difficulty levels without errors.
• Pause and Learn works for every unsafe choice and returns to the correct decision point.
• The Family Card and certificate export match the user’s inputs.
• The passport code restores progress on a second device.
• Calm Mode really removes timers and reduces shaking and sound.
• All content shows verifiedOn dates.
51.2 The 3D Motion QA Checklist
1.  No foot sliding: walking, carrying and wading never slide.
2.  Smooth blends: no pops between clips; transitions take 0.2 to 0.35 s.
3.  Hands hold things: props stay attached to the right hand socket in all clips.
4.  Water correctness: the gauge value always matches the visual level; wading slows characters as specified; debris floats naturally; foam and ripples appear at contacts.
5.  Smoke rule: crouching always improves visibility; standing in the smoke layer always reduces it.
6.  Earthquake timeline: the 3 s warning, the peak and the decay play in order; Calm Mode amplitudes are reduced; no abrupt camera snaps.
7.  Heat: shade really lowers the temperature and the haze; the cool grade is visible.
8.  Camera: no clipping through walls, no sickness-inducing movement, shake respects the Calm and Reduced Motion settings.
9.  Lighting: consistent shadows; interior lights go off and on as scripted.
10.  Audio: spatial panning matches positions; ducking works; subtitles match every spoken line.
11.  Performance: steady frame rate on a mid-range phone in the heaviest scene (flood with rain and 14 characters); dynamic resolution and Lite mode work.
12.  Calm and respectful tone: a reviewer plays each scene to check that nothing feels frightening beyond the intended mild tension.
51.3 Content and accessibility
• Every fact has a source and a date; an expert reviewed it. Subtitles are complete. Reduced Motion and text size controls work. Keyboard and touch controls work. Colors are readable and icons are not color-only.
• Test on Chrome, Safari (iPhone), Firefox and an Android phone, including a low-end device.
52. Timeline (Choose Your Plan)
4-day sprint (Tier 1)
• Day 1: repo, the village kit and the interior kit (download CC0 packs and generate hero models), the family characters and 25 clips, the landing page scene; write the flood and earthquake content.
• Day 2: build the engine (scene, camera, character animation, water, shake); implement F5, F6, E1 to E3, C1 to C9; go-bag game.
• Day 3: heat wave scene, the remaining actions, scoring, Family Card export, Myth vs Fact, audio and adaptive music, expert review request.
• Day 4: Motion QA, performance and Lite mode, fixes from the expert’s notes, launch assets and post.
10-day full plan (Tier 2)
• Days 1 to 2: kits, characters, clips, landing page. Days 3 to 4: engine core and the flood scene. Day 5: earthquake and heat wave. Day 6: fire and smog. Day 7: landslide and cold wave. Day 8: story mode, hazard hunt, alert reader, myths. Day 9: audio, VFX polish, expert review, fixes. Day 10: QA, mobile, launch.
53. Risks and Fallbacks
• 3D assets take too long: use CC0 kits for environments and props, generate only the family and a few hero props, reuse everything across scenes.
• Animation quality is uneven: use retargeted library motion for the core 20 clips and simplify the rest; shorten clips; hide transitions with the camera.
• Phones struggle: Lite mode with pre-rendered stills and the same decisions and scoring.
• Hosting blocks external files: use GitHub Pages as the host, or embed the logo and one small scene.
• Content errors: the verification protocol, an expert review, visible dates and a “Report an error” link.
• Tone risk: playtest with a few people, including someone who has lived through a disaster, and adjust or add a content notice if needed.
• Out of time: ship the flood, earthquake and heat wave, the go-bag game, the Family Card, Myth vs Fact and the Readiness Score. These alone deliver the core value.
54. Launch Plan
1.  Final check on a phone and on desktop with the QA lists.
2.  Capture: a 25 to 35 second recording (the hero cinematic, the river rising, the family walking to higher ground, the earthquake Drop-Cover-Hold sequence, the go-bag drag, the Family Card, the Readiness Score), plus 4 screenshots.
3.  Post in #builds: the live link, who it is for, what it does, and a prompt that invites replies (“What’s one thing in your family’s go-bag?”).
4.  Engage: answer every comment, thank people for corrections, and fix reported errors fast.
5.  Update during voting: add one new learn card, myth or hazard-hunt item per day.
Draft announcement
Tayyar: Disaster-Ready Pakistan. Be ready before it rises. A 3D preparedness game and toolkit for Pakistani families. Guide the Rashid family through floods, earthquakes, heat waves, fires and more: pack a go-bag, read the warning, act in a fully animated 3D scene, and recover. Finish with your Readiness Score and a printable Family Emergency Card to share with your relatives. Educational guide, based on official sources. Follow the warnings of your local authorities. What’s the first thing you’d put in your go-bag? [link]
55. The Master Prompt for Your Coding Assistant
Paste this (together with this document and your repo URL) into an AI assistant:
Build the game “Tayyar: Disaster-Ready Pakistan” exactly as described in the attached plan. Deliver one complete index.html (HTML, CSS and vanilla JavaScript) using Three.js r128 loaded from the pinned CDN URLs in section 41, loading all content from the JSON data files and all assets from the base URL I give you. Requirements: the cinematic 3D landing page with the flood intro (section 11); the camera rigs and trauma shake (section 14); the character animation system with the exact clip names, speed matching, layers and sockets (sections 15 and 36); the water shader with Gerstner waves, flow map, depth coloring, rising level curve, wading rules and floating debris (section 16); the fire and smoke-layer system (section 17); the earthquake timeline (section 18); the heat, landslide, smog and cold effects (sections 19 and 20); the lighting and post-processing (section 21); the interaction system (section 22); the adaptive spatial audio engine with three music stems, ducking and subtitles (section 23); every action in the Action Motion Catalog (sections 24 to 31) driven by data/actions.json; scenario timelines from JSON (section 43); the Readiness Score (section 44); passport-code saving with a localStorage fallback in try/catch and canvas export of the Family Emergency Card, certificate and share cards (section 45); automatic dynamic resolution and the Lite 2.5D fallback (sections 12 and 46); Calm Mode, Reduced Motion, subtitles and keyboard support; context-loss handling; a ?debug=1 panel; primitives as stand-ins for missing models; and the visible educational disclaimer. Do not invent safety facts: every guidance string must come from the data files. Output the complete file, not snippets.
56. What to Send Me to Start Building
1.  The public repo URL once the Tier 1 assets are uploaded (or tell me which CC0 kits you used so I can match file names).
2.  Which tier you are building and the deadline.
3.  Any file names that differ from this document.
4.  Your credit line (for example “Aijaz Shaikh”).
5.  Whether you want me to draft all the safety content (learn cards, myths, alerts, hazard-hunt items) as a structured first draft for you and an expert to verify against official sources. I will mark every instruction “to verify” and leave every number and phone number blank.
6.  Which hosting you will use (VibeFlow, GitHub Pages or both).
Once I have these, I will write the engine, the landing page, all the data files and the finished single-file game, with fallbacks so a missing asset never breaks the page.