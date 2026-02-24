# CLAUDE.md

## Project Overview

Generative vector ornament design system inspired by Louis Sullivan's architectural ornamental plates. The app produces parameterized SVG ornaments through a dual-window Electron desktop application (controls + live preview) and CLI demos.

## Tech Stack

- **Language**: TypeScript 5.6 (strict mode, ES2020 target, CommonJS modules)
- **Desktop**: Electron 39 with context isolation and preload bridges
- **UI**: React 18 + ReactFlow 11 (workflow node editor)
- **Bundler**: esbuild (renderer assets) + tsc (main process)
- **Runtime**: Node.js, ts-node for CLI scripts

## Repository Structure

```
src/
├── electron/                # Electron main process & IPC preload bridges
│   ├── main.ts             # Window management, IPC handlers, menu
│   ├── preloadControllers.ts
│   └── preloadPreview.ts
├── renderer/                # Browser-side React UI
│   ├── controllers.tsx      # ReactFlow-based workflow editor with sliders
│   ├── preview.ts           # Live SVG preview renderer
│   └── controllers.css
├── plates/                  # Core generative geometry engines
│   ├── plate1.ts            # Grid-based ornament with medallions, stems, leaves
│   ├── leaf.ts              # Parameterized leaf shapes with profile morphing
│   ├── stem.ts              # Stem generation with distributed leaves
│   ├── radialFlow.ts        # Circular energy flow system with sub-centers
│   └── inorganicSquare.ts   # Square-based motif construction
├── model/
│   └── types.ts             # Core types: OrnamentNode, Path, Transform, Vec2
├── export/
│   └── svg.ts               # SVG rendering & export (tree flattening, transforms)
├── types/                   # TypeScript type definitions
│   ├── controls.ts          # ControllerParams & defaults
│   ├── flow.ts              # FlowToolSettings configuration
│   ├── workflow.ts          # Workflow serialization types
│   └── renderer-env.d.ts    # Window global declarations
├── web/
│   └── ui.ts                # Web UI helpers (slider binding, scene building)
├── index.ts                 # CLI entry point (Plate 1 demo → plate1_example.svg)
└── plate2_leaf_demo.ts      # Leaf morphology demo → plate2_leaf.svg

public/                      # Bundled renderer assets (esbuild output + HTML)
dist/                        # Compiled TypeScript output (tsc)
```

## Build & Run Commands

| Command | Purpose |
|---------|---------|
| `npm run build` | Compile TypeScript to `dist/` and bundle renderer to `public/` |
| `npm start` | Full rebuild + launch Electron app |
| `npm run start:cli` | Run Plate 1 CLI demo (outputs `plate1_example.svg`) |
| `npm run demo:plate2:leaf` | Generate leaf study SVG |
| `npm run dev:renderer` | Watch-mode esbuild for renderer development |

Build pipeline: `tsc` compiles everything in `src/` to `dist/`, then esbuild bundles `controllers.tsx` and `preview.ts` as IIFE to `public/`.

## Architecture

### Data Model

All ornaments are represented as a tree of `OrnamentNode` (defined in `src/model/types.ts`):

- Each node has an `id`, `type` (container/axis/stem/leaf/medallion/overlay/auxiliary), `transform`, `paths`, and `children`
- Paths use `PathCommand` discriminated unions: M (move), L (line), Q (quadratic bezier), C (cubic bezier), Z (close)
- Generators return `OrnamentResult` containing a root node and bounding `Rect`

### Dual-Window IPC Flow

```
User adjusts sliders (Controllers window)
  → IPC: controller:update → Main process (stores currentParams)
  → IPC: preview:update → Preview window (re-renders SVG)
```

- Main process (`src/electron/main.ts`) holds authoritative `currentParams` state
- Preload scripts expose typed APIs (`controllersAPI`, `previewAPI`) via `contextBridge`
- Context isolation is enabled; `nodeIntegration` is disabled

### Generator Pattern

Each plate/study module exports a generator function:

```typescript
function generatePlate1(width, height, params: Plate1Params): OrnamentResult
function generateRadialFlowScene(settings: FlowToolSettings): OrnamentResult
function generateInorganicSquareScene(settings: InorganicSquareSettings): OrnamentResult
```

Generators build an `OrnamentNode` tree. The SVG exporter (`src/export/svg.ts`) flattens the tree, applies 2D matrix transforms, and converts path commands to SVG `d` attributes.

### Leaf Morphing

Leaf profiles (ovate, lanceolate, etc.) can be blended:

```typescript
const blended = morphLeaf(profile1, profile2, alpha); // alpha: 0..1
const geometry = createLeafGeometry({ profile: blended, ... });
```

## Code Conventions

- **PascalCase** for types, interfaces, enums (`OrnamentNode`, `Plate1Params`, `Vec2`)
- **camelCase** for functions, variables, parameters
- **kebab-case** for node IDs (`'flow-radials'`, `'plate1-root'`)
- Feature-based directory organization (`plates/`, `electron/`, `export/`, `types/`)
- Single responsibility per file; no barrel exports except entry points
- Generator functions are pure: they take parameters and return immutable `OrnamentResult` trees
- React state is managed with hooks (`useState`, `useCallback`, `useEffect`, `useMemo`) — no Redux or Context API
- Path-building uses helper functions from `src/model/types.ts` (`moveTo`, `lineTo`, `quadTo`, `cubicTo`, `closePath`)

## TypeScript Configuration

- `strict: true` — full strict type checking
- `forceConsistentCasingInFileNames: true`
- `jsx: "react-jsx"` — automatic JSX transform
- `rootDir: "src"`, `outDir: "dist"`
- `types: ["node"]` — only Node.js type definitions

## Testing & Linting

No test framework or linter is currently configured. Verification is done through:
- TypeScript strict mode (`tsc` catches type errors at build time)
- Visual inspection via the Electron preview window
- CLI demos producing SVG files for manual review

## Key Files for Common Changes

- **Add a new generator/plate**: Create in `src/plates/`, export a function returning `OrnamentResult`, wire into controls via `src/types/controls.ts`
- **Modify UI controls**: Edit `src/renderer/controllers.tsx` (ReactFlow nodes, sliders)
- **Change SVG rendering**: Edit `src/export/svg.ts`
- **Adjust parameter defaults**: Edit `src/types/controls.ts` (`defaultControllerParams`)
- **Add IPC channels**: Update `src/electron/main.ts` + corresponding preload script

## Workflow Persistence

The app saves/loads `.json` workflow files via Electron file dialogs. Workflow files contain ReactFlow node positions, edges, and controller parameters (see `src/types/workflow.ts`).
