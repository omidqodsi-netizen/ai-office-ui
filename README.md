# AI Office UI

An interactive isometric workspace for visualizing AI agents and virtual teams. Extracted from the visual studio of Ai Office v0.11.0, with the original illustrated scene and standalone demo data.

[فارسی](README.fa.md)

## Quick start

Extract the project and open `index.html` in a modern browser, or serve this directory with `python -m http.server 8000` and visit `http://localhost:8000`. No build step or external libraries are required.

## Features

- Original illustrated office background, interactive agent hotspots and animated SVG connections.
- Agent status, sample task progress, live wall feed, zoom, drag, fullscreen and list view.
- Local simulated team with manual advance, pause, reset and up to ten demo agents.
- English and Persian interfaces (use the language switch or `?lang=fa`).

## Integration

`assets/studio.js` exposes `window.AioStudio(host, onAgentClick, onAddAgent)`. Load the CSS and use a positioned host inside an element with ID `aio`. Call `studio.update(state)` with your own sanitized display data. See `assets/demo.js` for a complete example. Use `studio.fit()`, `studio.zoom(delta)` and `studio.visible(boolean)` for viewport controls. The renderer uses fixed illustrated desk positions, not a 3D engine. Additional agents use three extra positions. The demo limits agents to ten; custom layouts require modifying the position map.

Example display state:

```js
studio.update({
  employees: { a: { id: 'a', name: 'Researcher', role: 'analytics', active: true } },
  jobs: { j: { id: 'j', employee: 'a', state: 'running', progress: 40 } },
  routes: {}, transfers: [],
  live: { employees: { a: { activity: 'Researching' } }, operations: [], feed: [] }
});
```

This is a presentation layer, not an AI agent framework. It contains no CMS backend, database, authentication, API credentials or real AI execution. Demo changes are temporary; reloading resets them.

## License and scope

Released as v1.0.0 under the [MIT License](LICENSE). This repository contains only the standalone UI and simulated data; the proprietary Ai CMS and Ai Office backend are not included or licensed here. Redistribution of assets is subject to the rights held by the licensor. Some labels are embedded in the original Persian illustration and remain Persian in English mode.

Created by Omid Ghodsizadeh — Ai Office / Ai CMS.
