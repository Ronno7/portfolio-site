# SIM 335 Game Engine Architecture Assignment Portfolio

Ryan Smith's portfolio of six Unity assignments. Each entry defines the pattern or principle, describes how the project uses it, and links to the example, a playable WebGL build, and the scripts on GitHub.

**Live site:** https://ronno7.github.io/portfolio-site/

## Projects

| # | Pattern or principle | Project | Build | Source |
| --- | --- | --- | --- | --- |
| 1 | State | Nystrom's Heroine | [Play](https://ronno7.github.io/NystromsHeroine/) | [NystromsHeroine](https://github.com/Ronno7/NystromsHeroine) |
| 2 | Game development patterns | DesignPatternLab | [Play](https://ronno7.github.io/DesignPatternLab/) | [DesignPatternLab](https://github.com/Ronno7/DesignPatternLab/tree/CH10-12) |
| 3 | Spatial Partition | Outbreak | [Play](https://ronno7.github.io/SpatialPartition/) | [SpatialPartition](https://github.com/Ronno7/SpatialPartition/tree/PlusPlus) |
| 4 | Abstract Factory | Spawn Systems ++ | [Play](https://ronno7.github.io/NPCSpawner/) | [NPCSpawner](https://github.com/Ronno7/NPCSpawner/tree/spawn-systems-%2B%2B) |
| 5 | Single Responsibility Principle | Zap the Cubes | [Play](https://ronno7.github.io/HealthyNPCs/) | [HealthyNPCs](https://github.com/Ronno7/HealthyNPCs/tree/MoreHealthyNPCs) |
| 6 | SOLID | SOLID Selection ++ | [Play](https://ronno7.github.io/SOLIDSelection/) | [SOLIDSelection](https://github.com/Ronno7/SOLIDSelection/tree/%2B%2B) |

## Structure

```
index.html            The page
assets/css/styles.css Styles: light and dark themes, responsive layout, print
assets/fonts/         Self-hosted WOFF2 fonts and their licences
assets/img/           Screenshots from each live WebGL build (WebP, 960 × 600) and the social preview
favicon.svg
.nojekyll             Serve files as-is; no Jekyll build
```

Plain HTML and CSS, with no framework and no build step. The only script is a few lines that open the collapsed notes while printing and restore them afterwards.

## Fonts

- [Besley](https://github.com/indestructible-type/Besley) for headings
- [Atkinson Hyperlegible Next](https://github.com/googlefonts/atkinson-hyperlegible-next) for text

Both are licensed under the SIL Open Font License 1.1; the licence texts are in `assets/fonts/`. Code identifiers use the system monospace font.

## Preview locally

```sh
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

GitHub Pages serves the `main` branch from the repository root. Pushing to `main` publishes the site.
