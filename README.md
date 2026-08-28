# Color Block Push

Color Block Push is a small, mobile-friendly puzzle game inspired by 2048.

Push every colored block toward an edge. A block disappears when it reaches the edge with the same color. Clear the board to advance to the next randomly generated pixel-art level.

Features:

- Four-edge-color levels that are always solvable.
- Random pixel-art boards, with optional image-to-board conversion in Settings.
- Uploaded images are reduced to four dominant colors, which become the four edge colors.
- The first level is based on the penguin icon from the author's homepage.
- Custom board dimensions and edge colors.
- Touch swipes, arrow keys, WASD, and on-screen controls.
- Restart, automatic next-level progression, and animated movement/removal with powder-like particles.

Every level is generated from a known solution: the game simulates repeated edge pushes on the pixel shape first, assigns each tile the color of the push that removes it, and then uses that colored board. This accounts for blockers instead of relying on random colors.

The game is a dependency-free static site. Open `index.html` locally or publish the repository with GitHub Pages.

Play online: https://associatedprimeideal.github.io/ColorBlockPush/
