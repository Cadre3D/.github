<div align="center">

### Cadre reviews your CAD part for the problems that wreck a print — before you slice.

Model a part, and Cadre flags the manufacturability problems it can measure — thin walls, steep overhangs — and for the ones that come down to a dimension, suggests the exact parameter change. Accept or discard it with one click. An accept is a single, undoable edit on the feature tree.

[![Try it at cadre3d.com](https://img.shields.io/badge/Try%20it-cadre3d.com-2ea44f?style=for-the-badge)](https://cadre3d.com)

<sub>Runs in any modern browser — no install.</sub>

<!-- screenshot: cadre3d.com viewport with a modelled part selected and the AI review panel open. Frame it so a thin-wall flag is visible on the part and its suggestion shows the measured number and the fix, e.g. "measured min wall 0.42mm → 1.2mm". Landscape, ~1600px wide, light UI, opaque background so it reads on both GitHub themes. -->

</div>

Those flags aren't the AI eyeballing your geometry. The kernel measures them — wall thickness by casting rays inward, overhang angle against the build direction — and the review has to cite the number. A teammate can review too: they fork a copy, suggest a change, and their note arrives in the same inbox as the AI's, as a visual diff.

**Why I built it**

I started using Figma in 2018, and later read how they cut their load time 3× with WebAssembly. Rust and WASM suit a geometry kernel, so I built Cadre's on them — which is why the modelling and the checks run right there in the browser.

I didn't want to build another 2D design tool. The hard, useful problem is in 3D: catch the print-killing mistakes before the slicer does, and let a teammate review through the same surface, without handing over your file.

Live at [cadre3d.com](https://cadre3d.com) · [blog](https://cadre3d.com/blog) ✌️
