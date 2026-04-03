# 🎮 Lenny Pet

A pixel Tamagotchi pet for your website. Sits on your bento grid cards, reacts to clicks, can be thrown around, flies with balloons, does backflips, and has 150+ unique comments.

**Live demo:** [lenny.services](https://lenny.services)

## Features

- 🏠 **Sits on cards** — automatically positions on your bento grid tiles
- 🖱️ **Drag & drop** — grab him, move him, place him anywhere
- 🏈 **Throw physics** — yeet him with velocity, gravity does the rest
- 🎈 **Balloon return** — falls off screen? Floats back with a balloon, cursing you
- 👀 **Eyes follow cursor** — subtle eye tracking toward your mouse
- 🪑 **Sits down** — after 8s idle, takes a seat
- 😴 **Falls asleep** — after 30s, lies down with zzZ bubbles
- 🤸 **Double-click backflip** — click twice fast for a 360° flip
- ⬆️⬆️⬇️⬇️ **Konami code** — enter the code for POWER MODE with confetti
- 🌙 **Night mode** — sleepy comments after 22:00 Lisbon time
- 🔥 **Rage mode** — tracks throw count, gets increasingly upset
- 💬 **150+ comments** — card-specific, angry, sleepy, thrown, night mode
- 📱 **Touch support** — drag & throw on mobile
- ♿ **Reduced motion** — respects `prefers-reduced-motion`

## Usage (Astro)

Copy `Tamagotchi.astro` into your `src/components/` folder and import it:

```astro
---
import Tamagotchi from '../components/Tamagotchi.astro';
---

<Layout>
  <main>
    <!-- Your bento grid with .animate-fade-in-up tiles -->
  </main>
  <Tamagotchi />
</Layout>
```

The pet automatically finds elements with `.animate-fade-in-up` class and treats them as cards to sit on.

## Customization

Edit the comment arrays at the top of the file to add your own personality:
- `comments` — idle/click comments
- `angryComments` — when grabbed
- `thrownComments` — when thrown
- `cardCommentMap` — card-specific comments (detected by text content)
- `sleepComments` / `wakeUpComments` — sleep cycle
- `nightComments` — after 22:00

## Built with

- Astro components
- Vanilla JavaScript (no dependencies)
- SVG pixel art
- CSS animations
- `requestAnimationFrame` physics
- `IntersectionObserver` for visibility
- `ResizeObserver` for layout changes

## License

MIT — do whatever you want with it.

## Credits

Built by [Lenny Enderle](https://lenny.services) with [Claude Code](https://claude.ai).

*"I'm open source btw"* — Lenny Pet
