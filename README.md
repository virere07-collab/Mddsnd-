# Mood Weather

A SillyTavern extension that adds subtle background weather, mood tints and optional sound, triggered by keywords in the chat. Everything is an editable "effect", so you can change or add your own without touching the code.

## What it does

- **Weather:** rain, snow, petals, autumn leaves, fireflies, starry sky, fog, embers, ocean, dust motes. Light and heavy variants come from keyword weights (`drizzle:0.5`, `blizzard:1.8`).
- **Moods:** a soft tint over the screen (sad, happy, tense, romantic, flustered, angry, calm, melancholy, horror, mysterious, playful, sleepy, cozy).
- **Triggers:** one-shot effects such as a lightning flash with thunder.
- **Adult-only effects (off by default):** breathing/heat vignette, a short droplet burst, and sound-only triggers. They only work after you turn on "Enable adult-only effects".
- **Sound (off by default):** seamless ambient loops and one-shot sounds.

Effects fade in and out, stay for a few messages after the keyword is gone, and only use CPU while something is visible.

## Install

1. Put the whole folder (`manifest.json`, `index.js`, `style.css`, `sounds/`) in `SillyTavern/public/scripts/extensions/third-party/mood-weather/`, or install it from your GitHub repo with Extensions, then Install extension.
2. Restart SillyTavern and refresh the page.
3. Open Extensions and find **Mood Weather**.

## Add or edit effects

Open **Effects** in the panel. Tap any effect to change its keywords, look, color, strength and sound. Use **Add** to create a new weather, mood or trigger. Built-in effects have a **Reset to default** button.

Keyword rules (comma separated):

| Syntax | Meaning |
| --- | --- |
| `rain` | matches "rain", "rainy", "raining" (prefix match) |
| `sea!` | whole word only ("sea", not "search") |
| `storm:1.6` | strength weight (more particles, faster rain) |

Looks for weather: rain, snow, petals, leaves, fireflies, dust, stars, fog, embers, none.
Styles for moods: solid, soft-light, vignette, pulse (breathing).
Looks for triggers: flash, burst, none.

**Backup / share:** open "Backup / share effects (JSON)", press Copy all effects, and paste it somewhere safe. Import it back the same way.

## Sound

Files live in the `sounds/` folder. In an effect, type the file name (for example `rain.mp3`) or a full URL. Triggers accept several files separated by commas and pick one at random. Browsers only allow audio after a tap, so tap the screen once after enabling sound.

| File | Used by |
| --- | --- |
| `rain.mp3` | Rain |
| `snow.mp3` | Snow |
| `wind.mp3` | Petals, autumn leaves, fog |
| `night.mp3` | Fireflies, starry sky |
| `embers.mp3` | Embers |
| `ocean.mp3` | Ocean |
| `breathing.mp3` | Heat / breathing (adult) |
| `thunder1-3.mp3` | Lightning flash |
| `spurt1-3.mp3` | Burst (adult) |
| `lick1-3.mp3`, `suck1-3.mp3` | Sound-only triggers (adult) |

The loops were cut and cross-faded so they repeat without a gap, then volume-matched.

## Per chat

In the panel, **This chat only** lets you pick an ambient scene that stays on in that chat (for example fog) and a mute switch. A quick on/off button is also in the wand menu: "Toggle Mood Weather".

## Notes

- If weather is invisible in "Behind chat", your theme's chat background is opaque. Switch the layer to "Over chat".
- "Respect reduce motion" turns off particles and flashes on devices that ask for it.
- Check the license of every sound you publish in a public repo. The files here came from "no copyright" uploads, so verify the original sources and add credits if they require it.
