# 🔒 Deadlock Toolkit — OS Unit 4

An interactive Next.js application for understanding **Deadlock Detection, Prevention, and Recovery** in Operating Systems.

## Features

### ⚠️ Deadlock Detection (`/`)
- Interactive **Resource Allocation Graph (RAG)** builder
- Real-time **Wait-For Graph (WFG)** visualization with SVG
- Configurable processes (2–6) and resources (1–4)
- Banker-style cycle detection algorithm
- Coffman conditions display
- Preset examples (Deadlock / No Deadlock)
- Animated log terminal

### 🛡️ Deadlock Prevention — Banker's Algorithm (`/prevent`)
- Full **Banker's Algorithm** implementation
- Allocation + Maximum matrix input
- Auto-computed **Need Matrix** and Available resources
- Animated **safe sequence** with step-by-step explanation
- Safe / Unsafe state detection
- Preset exam examples (Safe & Unsafe)

### 🔄 Deadlock Recovery (`/recover`)
- **Process Termination** simulation
- **Rollback (Checkpoint)** simulation
- **Resource Preemption** simulation
- Animated process node state transitions (stuck → killed/running/rollback)
- Step-by-step recovery timeline
- Priority-based victim selection

## Tech Stack

- **Next.js 14** (App Router)
- **TypeScript** — fully typed algorithms and components
- **Tailwind CSS** — utility-first styling
- **SVG** — custom graph visualizations (no external charting library)
- **CSS Animations** — smooth transitions throughout

## Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Open http://localhost:3000
```

## Project Structure

```
deadlock-toolkit/
├── app/
│   ├── layout.tsx          # Root layout with fonts & metadata
│   ├── globals.css         # CSS variables, animations, custom components
│   ├── page.tsx            # / → Detection page
│   ├── detect/page.tsx     # /detect route
│   ├── prevent/page.tsx    # /prevent route
│   └── recover/page.tsx    # /recover route
├── components/
│   ├── Header.tsx          # Top navigation bar
│   ├── TabBar.tsx          # Tab navigation (detect/prevent/recover)
│   ├── TabShell.tsx        # Layout wrapper for route pages
│   ├── Card.tsx            # Reusable card + card title components
│   ├── LogTerminal.tsx     # Animated log terminal output
│   ├── GraphVisualizer.tsx # RAG + WFG SVG visualizers
│   ├── DetectPanel.tsx     # Full detection panel
│   ├── PreventPanel.tsx    # Full prevention panel (Banker's)
│   └── RecoverPanel.tsx    # Full recovery panel
└── lib/
    └── algorithms.ts       # All OS algorithms + TypeScript interfaces
```

## Algorithms Implemented

| Algorithm | File | Description |
|-----------|------|-------------|
| Deadlock Detection | `lib/algorithms.ts` | Banker-style work-finish algorithm on allocation/request matrices |
| Wait-For Graph Cycle Detection | `lib/algorithms.ts` | DFS-based cycle detection in process wait graph |
| Banker's Algorithm | `lib/algorithms.ts` | Need matrix computation + safe sequence search |
| Process Termination | `lib/algorithms.ts` | Priority-based victim selection |
| Checkpoint Rollback | `lib/algorithms.ts` | Work-done based rollback candidate selection |
| Resource Preemption | `lib/algorithms.ts` | Resource forcibly reallocated from victim process |

## Color Coding

| Color | Meaning |
|-------|---------|
| 🔴 Red (`#ff4757`) | Detection / Deadlock / Unsafe |
| 🟢 Green (`#2ed573`) | Prevention / Safe / Running |
| 🟡 Orange (`#ffa502`) | Recovery / Warning / Rollback |
