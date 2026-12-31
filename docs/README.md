# uDesign documentation

uDesign is a browser-based design tool for game makers: lay out HUDs and menus that adapt to different aspect ratios, map a game world as linked cards and nested maps, and write branching quests whose choices unlock from items, skills, and story flags. It exports a Godot 4 project, an atlas with JSON, and a world.json file. It is desktop-first (editing needs a screen at least 768 px wide), has no Unity export yet, and stores projects only in the browser.

## Contents

- [Try it](#try-it)
- [Features](#features)
- [Platforms and technology](#platforms-and-technology)
- [Source code](#source-code)

## Try it

- Open the [live demo](https://udesign-omega.vercel.app) in a browser.
- Watch the [promo video](https://udesign-omega.vercel.app/showcase/promo.mp4).
- See the screenshots in the [README](../README.md).

## Features

- Canvas editor with snapping, layers, groups, and undo and redo
- Game components: value bar, minimap, inventory, dialog, button, touch joystick
- Anchors and safe area previewed at 16:9, 21:9, 4:3, and 19.5:9
- Play mode with keyboard, gamepad, and mouse navigation
- Checks for TV text size, contrast, and touch target size
- World graph of linked cards for places, NPCs, items, skills, and quests
- Nested maps with pins: zoom into a pin to open the map inside it
- Terrain brush for painting your own maps, or upload an image
- Quest flow editor with conditions, effects, a try mode, and dead-end warnings
- Export to a Godot 4 project, atlas with JSON, PNG, and world.json

## Platforms and technology

| | |
|---|---|
| Version | 0.1.0 |
| Category | Developer Tools |
| Platforms | Web |
| Built with | React, TypeScript, Vite, Zustand, Canvas 2D, IndexedDB, fflate, Vitest, Playwright, Godot |

## Source code

This repository is the public showcase. The source code is kept in a private repository and is available on request for hiring and client reviews.

Changes are listed in the [changelog](../CHANGELOG.md).
