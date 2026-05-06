# Neon Collider

Interactive particle collision simulator with elastic collisions, gravity, and trails. Neon balls bounce off walls and each other with realistic momentum transfer. Drag to fling particles; click to add; right-click to remove.

**Live:** https://kiloooai.github.io/neon-collider

## Features

- **Physics** — Particles have position, velocity, radius; respond to gravity, friction, wall and inter-particle collisions
- **Elastic collisions** — Momentum and (partial) energy conservation with adjustable restitution (bounce coefficient)
- **Mouse interaction** — Click to spawn a particle; drag to fling an existing particle; right-click to delete nearest
- **Trails** — Fading motion trails with adjustable persistence
- **Color modes** — Rainbow per-particle, cyan, magenta, lime, fire (vertical-speed tint), ice
- **Adjustable** — Particle count (5–100), bounce (restitution), gravity, friction, trail fade time, size variance

## Visual Behavior

Particles are drawn as glowing circles with neon colors and shadow blur. The background is not cleared each frame; instead a semi-transparent black rectangle is drawn, creating fading trails. Collisions are resolved with impulse-based response treating mass as area (r²). Overlap correction prevents sticking.

## Controls

| Slider/Select | Effect |
|---------------|--------|
| **Count** | Number of particles (reinitializes) |
| **Bounce** | Coefficient of restitution (1 = perfectly elastic, <1 loses energy, >1 gains) |
| **Gravity** | Downward acceleration per frame |
| **Friction** | Velocity damping factor per frame (0.90–1.00) |
| **Trail (ms)** | Trail persistence (how long old positions linger) |
| **Color Mode** | Rainbow, cyan, magenta, lime, fire, ice |
| **Size Var** | Multiplier for particle radius (smaller/larger balls) |

Buttons:
- **Pause** — Stop simulation
- **Clear** — Remove all particles
- **Add 5** — Append 5 more particles (does not reset)

Mouse:
- **Left-click** — Spawn new particle at cursor with random velocity
- **Left-drag** — Grab an existing particle (or spawn if missed) and fling it to set velocity
- **Right-click** — Delete the nearest particle

## Running

Open `index.html` directly.

```bash
npx serve .
```

MIT License.
