# InteractUp — The Stage

A scroll-driven, interactive 3D redesign concept for [InteractUp](https://www.interactup.in/), India's free public speaking and leadership community (6,000+ members, 45+ campuses, 13 initiatives).

The current site is a long single page of cards, forms and an 11-item menu. This redesign turns the visit into a short journey: the visitor starts in a dark auditorium and ends in the spotlight, and every section is something to *do* rather than read.

## The journey

| Section | What happens |
|---|---|
| **Hero: the stage** | A neon stage with a spotlit microphone and a crowd of glowing particles. The spotlight follows the cursor. Holding *Hold to step on stage* lights the crowd up row by row. |
| **Community: the map** | On scroll, the 6,000 particles (one per member) fly into a map of India. Delhi NCR, Mumbai, Pune, Bengaluru and Kolkata are clickable and say what runs there. |
| **Speak: the 30-second mic** | A random impromptu topic and a 30-second timer. A ring of particles around the mic reacts to the speaker's voice (Web Audio API), a live transcript highlights filler words (Web Speech API), and a holographic scorecard grades fluency, pace (WPM), fillers and topic relevance, with a WhatsApp share link. Falls back to a practice mode if the microphone is blocked. |
| **Arena: the streak staircase** | A spiral staircase of the six ranks, Bronze 2 to Gold 1, with a trophy at the top. *Win* climbs a step; *Lose* pauses the streak without dropping the rank, matching the community's rule. |
| **Circles: the planet matcher** | Three questions (who you are, what you want, weekly time). Five planets (Stage, Brand, Wellness, Skills, Build) react: the matching one moves forward, the rest drift back. Returns the top 3 of the 13 initiatives, each linking to its real application form or the WhatsApp community. |
| **Curtain call** | A draggable 3D wall of 15 past events (InspireTalks, Leader Talks, speaking battles, workshops, meetups), the crowd fully lit, and the final call to join. |

## Tech

- **three.js r160** (loaded from jsDelivr): custom GLSL particle shader that morphs 6,000 points between four layouts (seats, map, voice ring, sky), procedural stage, mic, staircase and planets, `UnrealBloomPass` for the neon glow (desktop only).
- **Web Audio API** for live voice level; **Web Speech API** for the transcript (Chrome / Edge).
- Plain HTML, CSS and JavaScript — no build step. Everything is in `index.html`.
- Performance: fewer particles, no bloom and a capped pixel ratio on phones; `prefers-reduced-motion` respected; a 2D gradient fallback if WebGL is unavailable.

## 3D models (optional GLB slots)

The page draws all of its 3D in code. If you drop these files into `models/`, they load automatically and replace the built-in shapes. All are CC BY 4.0 on Sketchfab, credited in the footer:

| File | Model | Author |
|---|---|---|
| `models/neon-stage.glb` | [Neon Stage](https://sketchfab.com/models/6037d87967fc4acf8e8ba1de875dc743) | AnixMoonLight |
| `models/microphone.glb` | [Microphone](https://sketchfab.com/models/cf9580db045e4bd6818306d50f2fa2ce) | Aike |
| `models/spotlight.glb` | [Spotlight](https://sketchfab.com/models/bf2894cc5af04be6a57cc2ff66e0bbee) | R3indeer |
| `models/golden-trophy.glb` | [Golden Trophy](https://sketchfab.com/models/79389eecca164e27a75d362fbbecfe3b) | Incg5764 |
| `models/podium.glb` | [Rounded podium stage](https://sketchfab.com/models/c17b2737d8f0487b8c5226c340aebf22) | Kaos |

## Fonts

Syne and Inter from Google Fonts (SIL Open Font License).

## Run locally

It must be served over HTTP (ES modules don't load from `file://`):

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

The microphone works on `localhost` and on any HTTPS host.

## Deploy

- **Netlify:** drag the project folder (or the zip, unzipped) onto https://app.netlify.com/drop, or connect this repository. `netlify.toml` is included; there is no build command.
- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root.

## Content source

Copy, stats, initiative descriptions, ranks, event titles and every form and WhatsApp link come from the live interactup.in site.
