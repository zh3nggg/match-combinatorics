# Rebuilding the MATCH map

From the repository root in a Git checkout with full history, run `node atlas/build.mjs` with Node.js 22 or later. No network connection or package installation is required. The command writes a standalone viewer, SVG previews and a Pages marker under `docs/`. Open `docs/index.html` directly or use the [online view](https://zh3nggg.github.io/match-combinatorics/). A link ending in `#research/lists` selects the starting topic.

[Topics and arrows](topics.json) are a documented selection of dependencies, comparisons and questions. Each named connection points to a source passage at the most recent paper or code revision. Claims have their own [verification grades](../STATUS.md).

[Unnamed points](unnamed.json) show recorded assistance, status and links, without source labels or mathematical claims. Grouped implementation modules, if present, do not count as public evidence. Coordinates are deterministic positions for reading a network. They encode neither proof strength nor subject distance.

This viewer adapts the [TROIKA map](https://github.com/zh3nggg/troika-three-body/tree/cfcbfc01a87ddf8145a1246273801541d2efa609/atlas) by zh3nggg for MATCH. See the [licence](../LICENSE).
