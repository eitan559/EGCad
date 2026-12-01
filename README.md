# EGCad

**Parametric 3D CAD Desktop Application — 100% Offline**

EGCad is a fast, local-first parametric 3D CAD desktop app built with Electron, TypeScript, React, Three.js (`three-mesh-bvh`), and Zustand.

---

## Download

Get the latest installer from the **[Releases](../../releases/latest)** page:

- **Windows (x64)**: `EGCad Setup 0.1.0.exe` (~88.8 MB, NSIS installer with `.egcad` file association)

---

## Key Features

- **2D Parametric Sketching & Constraint Solver**
  - Sketch on Origin Planes (`Top XZ`, `Front XY`, `Right YZ`)
  - Tools: Line, Rectangle, Circle, Arc, Polyline, Spline, Sketch Fillet, Trim, Dimension, and Construction Geometry
  - Constraints: Horizontal, Vertical, Coincident, Parallel, Perpendicular, Equal, Tangent, Distance, and Radius
- **Solid Modeling & Feature Graph**
  - Primitives: Box, Cylinder, Sphere, Cone, Torus
  - Sketch-to-Solid: Extrude & Revolve
  - Non-destructive Feature Graph with suppress, visibility toggles, and full Undo/Redo
- **3D Modify Operations**
  - Boolean, Fillet (radius & segments), Chamfer, Shell (wall thickness & open faces), Mirror, Linear Pattern, Circular Pattern
- **Precision 3D Viewport**
  - Three.js WebGL + `three-mesh-bvh` accelerated face/edge/vertex picking
  - Interactive ViewCube, Perspective/Orthographic toggle, grid snapping, and box select
- **Import, Export & 3D Print Check**
  - Formats: `.egcad`, `.step` / `.stp`, `.3mf`, `.stl`, `.obj`, `.gltf` / `.glb`
  - Built-in 3D Printability Check: manifold/watertight check, normal orientation, volume (cm³), bounding box (mm), and minimum wall thickness
- **Desktop Reliability**
  - Fully offline, custom frameless titlebar, multi-tab & multi-window support, and 30-second crash-recovery autosave

---

## Keyboard Shortcuts

| Action | Windows / Linux | macOS |
| --- | --- | --- |
| New Project Tab | `Ctrl+N` | `Cmd+N` |
| New Window | `Ctrl+Shift+N` | `Cmd+Shift+N` |
| Open Project | `Ctrl+O` | `Cmd+O` |
| Save / Save As | `Ctrl+S` / `Ctrl+Shift+S` | `Cmd+S` / `Cmd+Shift+S` |
| Undo / Redo | `Ctrl+Z` / `Ctrl+Y` | `Cmd+Z` / `Cmd+Shift+Z` |
| Settings | `Ctrl+,` | `Cmd+,` |
| Fit All | `F` | `F` |
| Perspective / Orthographic | `5` | `5` |
| Front / Top / Right / Iso | `1` / `2` / `3` / `0` | `1` / `2` / `3` / `0` |
| Toggle Grid | `G` | `G` |
| Multi-select | `Shift+Click` | `Shift+Click` |
| Box Select | `Left-Drag` | `Left-Drag` |

---

## Build from Source

```bash
npm install
npm run dev          # Run in development mode
npm run dist:win     # Windows NSIS installer
npm run dist:mac     # macOS DMG (x64 + arm64)
npm run dist:linux   # Linux AppImage
```

## License

MIT
