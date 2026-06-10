# ● DOTFIELD

Interactive dot-grid background generator. Tweak the field live, then ship it as a **Framer code component** or a **standalone HTML page**.

![DOTFIELD](https://img.shields.io/badge/single%20file-zero%20dependencies-c6f24e)

## Use it

Open `index.html` in any browser. That's the whole app — one file, no build, no dependencies.

- **Grid** — spacing and dot size
- **Shape** — circle, square, diamond, ring, cross, sparkle
- **Interaction** — static, pull, push, wave, magnify, ripple (click to emit)
- **Color** — dot, active (cursor-energized), background, or transparent
- **⚄ Randomize** — roll through curated palettes and settings

## Export

| Button | What you get |
| --- | --- |
| **Copy Framer Component** | A complete `.tsx` code component with your settings baked in as defaults and full property controls. In Framer: *Assets → Code → New component* → paste → drag onto your canvas. |
| **Export HTML** | `dotfield.html` — a standalone page with the field fixed behind a `.content` div. |
| **{ } view code** | Both outputs in a modal for manual copying. |

## How it works

A single framework-free canvas engine (`createDotField`) drives the live preview *and* gets embedded verbatim into both exports — what you see is exactly what you ship. The grid auto-caps at ~18k dots so 4K fullscreen stays smooth, and pointer events are tracked at the window level so the interaction works even with content layered on top.

---

Built with [Claude Code](https://claude.com/claude-code).
