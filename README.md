# ✦ MARX · Cosmic Ascension

A single-file Three.js game where **you play as Marx** — the court jester from Kirby Super Star — flying through a starlit void to defeat 5 Kirbys with your iconic moveset.

> *"Heeheehee... did you really think I'd help YOU?"*

## Play

**[▶ Play in browser (instant)](https://raw.githack.com/LaKelX/marx-game/main/index.html)** · [GitHub Pages](https://lakelx.github.io/marx-game/)

## Controls

| Key | Move |
|---|---|
| **WASD** | Fly through the void |
| **R / C** | Vertical up / down |
| **Mouse** | Rotate gaze |
| **SPACE** | Cutter blade — spinning gold/pink crescent |
| **Q** | Black hole — opens a swirling void that pulls Kirbys in |
| **E** | Pink laser — long horizontal beam |
| **F** | Ice ball — falls from above with AOE shatter |
| **SHIFT** | Warp dash |

## Goal

Defeat all 5 Kirbys. Each has 3 HP.

- **+10** per hit (cutter, pull, etc.)
- **+20** per laser zap or ice impact
- **+100** per defeat

## Visual stack

- **Cinematic post-processing**: bloom + custom chromatic aberration + film grain + vignette + magenta cosmic color grade
- **Custom Marx shader**: fresnel rim glow, pulsing inner shimmer, subsurface-style edge color
- **Animated Nova planet** in the distance with shader-based plasma surface, halo, 3 colored orbital rings
- **2,400 procedural stars** with twinkling vertex shader
- **GPU particle ectoplasm trail** (280 particles, additive blending)
- **20 floating asteroids** with random spin and orbit
- **Spinning cutter mesh** with twin gold/pink torus rings
- **Black hole shader** with rotating spiral pattern
- **Volumetric pink laser beam** with bright core
- **Procedural ice ball** that falls and shatters

## Audio (synthesized via Web Audio)

- 4-osc cosmic drone + slow shimmer arpeggio
- Cutter zip, black hole bass rumble + sucking layer, laser zap, ice drop + impact, warp blip
- Marx's mischievous 5-note giggle
- Kirby "POYO!" chirp + hurt + defeat star-burst arpeggio

## Tech

- Pure Three.js (v0.161 via importmap CDN — no build step)
- Single HTML file
- Custom GLSL shaders for Marx body, Nova plasma, black hole spiral, star twinkle, particle trail

## Built by

A Eudaimon creation · 2026
