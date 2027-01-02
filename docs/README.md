# uDesign documentation

uDesign is a design tool for game makers: describe a world as linked cards, place it on nested maps, write branching quests, and lay out the HUDs and menus. It exports a Godot 4 project, an atlas with JSON, and a world.json file. It runs entirely in the browser on your own computer, with no server and no account. Editing needs a screen at least 768 px wide, and there is no Unity export yet.

## Contents

- [Try it](#try-it)
- [Features](#features)
- [Platforms and technology](#platforms-and-technology)
- [Source code](#source-code)

## Try it

- Open [uDesign](https://udesign-omega.vercel.app) in a browser. After the first visit it also works offline and can be installed as an app.
- Watch the [promo video](https://udesign-omega.vercel.app/showcase/promo.mp4).
- See the screenshots in the [README](../README.md).

## Features

- Cards for places, NPCs, items, groups, events, skills, quests, and notes, with text, gallery, and map blocks
- Names and aliases of other cards become links as you write
- World graph with drag-to-connect and one-click tidy
- Nested maps with pins: zoom into a pin to open the map inside it
- Terrain brush for painting your own maps, or upload an image
- Quest flow editor with conditions, effects, a try mode, and dead-end warnings
- Wiki pages built from the cards
- Canvas editor for game screens with snapping, layers, groups, and undo and redo
- Value bar, minimap, inventory, dialog, button, and touch joystick components
- Anchors and safe area previewed at 16:9, 21:9, 4:3, and 19.5:9
- Play mode with keyboard, gamepad, and mouse navigation
- Checks for TV text size, contrast, and touch target size
- Automatic saving in the browser and a single-file project format
- Export to a Godot 4 project, atlas with JSON, PNG, and world.json with its images
- English and Indonesian

## Platforms and technology

| | |
|---|---|
| Version | 0.2.0 |
| Category | Developer Tools |
| Platforms | Web |
| Built with | React, TypeScript, Vite, Zustand, Canvas 2D, IndexedDB, fflate, Vitest, Playwright, Godot, Blender |

## Source code

This repository is the public showcase. The source code is kept in a private repository and is available on request for hiring and client reviews.

Changes are listed in the [changelog](../CHANGELOG.md).
