# Frozen Lake Overlay

A standalone frozen-lake overlay for a prompt box: ice forms over the surface, scenes play on it (ice fishing, kite flying, ice hockey, ice skating), and clicking inside the box melts the ice from that point. Typing thaws it; leaving it idle re-freezes it.

**Live demo:** https://faizanahmadkhichi.github.io/frozen-lake/

## Run it

Open `index.html` in a browser. Everything is in that one file — no build step, no dependencies, no network calls.

## Controls

- **Freeze Over** — form the ice
- **Thaw / Melt** — melt it away
- **Scene** — Auto Cycle, Ice Fishing, Kite Flying, Ice Hockey, or Ice Skating
- **Theme** — Dark or Light
- **Auto re-freeze** — after a thaw, freeze again once idle (6s idle, 6s post-thaw cooldown)
- **Frost depth / Edge fade / Horizon dip** — engine look toggles
- **Headroom / Refraction / Chromatic / Pixel grid** — live sliders
- Click inside the box to melt the ice from that point

`prefers-reduced-motion` is respected automatically: the engine switches to a static snapshot with a gentle fade-thaw.

## API

The demo exposes a small documented surface on `window.FrozenLake`:

```js
FrozenLake.freeze();              // start freezing now
FrozenLake.thaw({ x, y });        // melt from a point in box pixels
FrozenLake.playScene("ice-hockey");
FrozenLake.setAutoCycle();        // automatic scene rotation
FrozenLake.setTheme("light");
FrozenLake.setOptions({           // all optional, applied live
  frostDepth: true,
  edgeFade: true,
  headroom: 56,                   // px of sky above the box
  horizonDip: true,
  pixelGrid: 1,                   // pixel-grid scale multiplier
  refraction: 2.8,                // ice-lens displacement strength
  chromatic: 0.12,                // chromatic aberration split
  autoRefreeze: true,
});
await FrozenLake.warmup();        // pre-generate ice textures in idle time
FrozenLake.dispose();             // cancel rAF/observers, release resources
FrozenLake.phase;                 // "waiting" | "freezing" | "frozen" | "thawing"
```

The actor safe zone is measured from the actual UI inside the box (textarea and buttons), so skaters, holes, and props avoid the real elements instead of a hardcoded corner.
