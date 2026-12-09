# SIM 335 Game Engine Architecture Assignment Portfolio

Ryan Smith's portfolio of six Unity assignments. Each entry defines the pattern or principle, describes how the project uses it, and links to the example, a playable WebGL build, and the scripts on GitHub.

**Live site:** https://ronno7.github.io/portfolio-site/

## Projects

| # | Pattern or principle | Project | Build | Source |
| --- | --- | --- | --- | --- |
| 01 | State | Nystrom's Heroine | [Play](https://ronno7.github.io/NystromsHeroine/) | [NystromsHeroine](https://github.com/Ronno7/NystromsHeroine) |
| 02 | Game development patterns | DesignPatternLab | [Play](https://ronno7.github.io/DesignPatternLab/) | [DesignPatternLab](https://github.com/Ronno7/DesignPatternLab/tree/CH10-12) |
| 03 | Spatial Partition | Outbreak | [Play](https://ronno7.github.io/SpatialPartition/) | [SpatialPartition](https://github.com/Ronno7/SpatialPartition/tree/PlusPlus) |
| 04 | Abstract Factory | Spawn Systems ++ | [Play](https://ronno7.github.io/NPCSpawner/) | [NPCSpawner](https://github.com/Ronno7/NPCSpawner/tree/spawn-systems-%2B%2B) |
| 05 | Single Responsibility Principle | Zap the Cubes | [Play](https://ronno7.github.io/HealthyNPCs/) | [HealthyNPCs](https://github.com/Ronno7/HealthyNPCs/tree/MoreHealthyNPCs) |
| 06 | SOLID | SOLID Selection ++ | [Play](https://ronno7.github.io/SOLIDSelection/) | [SOLIDSelection](https://github.com/Ronno7/SOLIDSelection/tree/%2B%2B) |

## Structure

```
index.html            The page
assets/css/styles.css Styles: light and dark themes, responsive layout, print
assets/img/           Screenshots from each live WebGL build (WebP, 960 × 600) and the social preview
favicon.svg
.nojekyll             Serve files as-is; no Jekyll build
```

Plain HTML and CSS: no framework, no JavaScript, no build step.

## Preview locally

```sh
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

GitHub Pages serves the `main` branch from the repository root. Pushing to `main` publishes the site.
