# rnoise

Fast, zero-GC procedural noise library for **Ryn** (`Perlin 2D/3D`, `Simplex 2D`, `Worley/Voronoi 2D`, `FBM`, `Ridged`, `Billow`, `Domain Warping`, and `2D/3D Hashing`).

## Quick Start
```ryn
use rnoise::fractal

fun main() {
    n := fractal::Noise::new(42)
        .with_frequency(0.04)
        .with_octaves(5)

    height := n.fbm2d_01(120.0, 85.0)
    ridge := n.ridged2d(120.0, 85.0)
    echo "height={height} ridge={ridge}"
}
```
