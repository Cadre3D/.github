# Cadre

An AI co-reviewer for parametric CAD. Runs in your browser → [cadre3d.com](https://cadre3d.com)

Model a part, and Cadre's AI reviews it for manufacturability problems — thin walls, sharp internal corners, overhangs, undercuts — and suggests parameter changes to fix them. Accept or discard each one.

Your collaborators review the same way. Their notes and the AI's land in the same place, and you decide what to keep.

## Why I built it

I started using Figma in 2018 and later read how they cut their load time 3× with WebAssembly. That sold me on the browser as a place for real tools, and on Rust and WASM, which happen to suit a geometry kernel well.

I didn't want to redo Figma in 2D. The web is good at connecting people, so I picked the version of that problem that's genuinely hard: real-time collaboration on 3D geometry.

Live at [cadre3d.com](https://cadre3d.com) ✌️
