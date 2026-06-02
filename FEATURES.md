# smartmet-library-tron — Feature List

A structured inventory of capabilities provided by the tron library.
Use as a checklist when drafting release notes. When new functionality
is added, append the new entry under the matching section (and bump
the *Last updated* line at the bottom).

`smartmet-library-tron` is a **header-only** (with one small `.cpp`
helper) C++ contouring library for the SmartMet ecosystem. It is
templated over the caller's grid representation and produces filled
contours (isobands) and contour lines (isolines) as a stream of
moveto / lineto / closepath operations on a caller-supplied path
adapter. It is the original FMI contouring library and is still used
where the trax library's marching-squares output is not required.
All public types live in the `Tron::` namespace.

---

## 1. Core contouring API

- **`Tron::Contourer<Traits>`** — the templated contouring class,
  derives from one of the interpolation policies.
- **`Contourer::fill(path, grid, lolimit, hilimit)`** — produce
  isoband fill paths between two value limits.
- **`Contourer::fill(path, grid, lolimit, hilimit, hints)`** —
  hint-accelerated variant.
- **`Contourer::line(path, grid, value)`** — produce isoline paths at
  a single value.
- **`Contourer::line(path, grid, value, hints)`** — hint-accelerated
  variant.
- **Output via the caller's `PathAdapter`** — `moveto(x, y)`,
  `lineto(x, y)`, `closepath()`. Tron never owns the geometry; the
  adapter does.

## 2. Grid abstraction (template parameter)

Tron is templated over the user's grid type. The grid must expose:

- **`value_type operator()(i, j) const`** — value at cell `(i, j)`.
- **`coord_type x(i, j) const`** / **`y(i, j) const`** — world
  coordinates of cell vertex.
- **`bool valid(i, j) const`** — whether the cell starting at
  `(i, j)` is valid.
- **`size_type width()` / `height()`** — grid dimensions.
- **Up-right convention** — increasing `j` implies increasing
  Y-coordinate.

This means tron operates directly on the caller's data with **zero
copying**.

## 3. Interpolation policies

Each is a template parameter selecting how cell-internal value
locations are interpolated:

- **`Tron::LinearInterpolation`** — standard linear interpolation
  along cell edges and across the cell.
- **`Tron::LogLinearInterpolation`** — log-linear interpolation
  (useful for parameters spanning multiple orders of magnitude, e.g.
  precipitation, optical depth).
- **`Tron::NearestNeighbourInterpolation`** — nearest-neighbour
  ("blocky") rendering.
- **`Tron::DiscreteInterpolation`** — discrete-class contouring
  for categorical data (e.g. weather symbols).

## 4. Traits

- **`Tron::Traits<Grid, PathAdapter, Interpolation>`** —
  configuration trait wiring grid + path + interpolation policy.
- **`Tron::Missing`** — missing-value marker / detection helper.

## 5. Spatial hints (acceleration)

- **`Tron::Hints<Grid>`** — pre-built per-row min/max value
  envelopes for the grid. Enables O(width * height_visited) instead
  of O(width * height) contouring when only a subset of cells
  matter.
- **`Tron::CoordinateHints<Grid>`** — hints keyed by coordinate
  range, so callers can ask "contour only inside this bbox".
- **Hints are reusable** — build once per grid, query for many
  levels.

## 6. Path / edge construction

Internal classes that turn raw cell intersections into clean
polygons:

- **`Tron::Edge`** — directed contour edge.
- **`Tron::Ring`** — closed ring built from edges; the contourer
  ensures the "inside" is always to the right, so shells come out
  clockwise and holes counter-clockwise automatically.
- **`Tron::FmiBuilder`** — replacement for the slower GEOS builder.
  Sorts edges lexicographically, then walks them into polygons and
  polylines via integer index lookups.
- **`Tron::FlipGrid` / `FlipSet`** — internal flip-bookkeeping
  during grid traversal.

## 7. Smoothing & preprocessing

- **`Tron::SavitzkyGolay2D::smooth(grid, length, degree)`** — apply
  2-D Savitzky-Golay smoothing to a grid before contouring. Supports
  lengths 0..6 and polynomial degrees 0..5.
- **`Tron::SavitzkyGolay2DCoefficients`** — precomputed kernel
  coefficients.
- **`Tron::MirrorMatrix`** — mirror-boundary wrapper used by the
  smoother to handle edges without special-casing.

## 8. Utility primitives

- **`Tron::SmallVector<T, N>`** — fixed-capacity vector with stack
  storage; used for per-cell scratch space without heap traffic.
- **`Tron::robin_hood::*`** — bundled Robin Hood hash map / set used
  by the polygon-building algorithm.

## 9. Algorithm guarantees

- **Right-side-inside convention** — every emitted edge is oriented
  so the "inside" of the contour is on the right. Therefore:
  - Shells are clockwise.
  - Holes are counter-clockwise.
- **Lexicographic edge sort** — `FmiBuilder` exploits this for fast
  match-up of polygon edges via integer index arithmetic instead of
  spatial joins.
- **Sequential walk** — polygon assembly is O(E log E) for the
  sort, then O(E) for the walk.

## 10. Testing

- **Boost.Test** standalone executables under `test/`:
  - `CoordinateHintsTest.cpp`
  - `EdgeTest.cpp`
  - `FlipGridTest.cpp`
  - `HintsTest.cpp`
  - `MirrorMatrixTest.cpp`
  - `SavitzkyGolay2DTest.cpp`
  - `SmallVectorTest.cpp`
- **Per-test build**: `make` in the root then
  `cd test && make HintsTest && ./HintsTest`.

## 11. Build & integration

- **Output**: `libsmartmet-tron.so` (mostly a vehicle for the public
  headers + the small `FmiBuilder.cpp` and `FlipGrid.cpp` non-template
  helpers).
- **Header-only consumers** can include `tron/Tron.h` and link the
  shared library for the helper symbols.
- **Build**: `make`.
- **Install**: `make install`.
- **RPM**: `make rpm`.
- **Windows build entry point**: `make.cmd`.
- **Public headers** installed under `/usr/include/smartmet/tron/`.

---

*Last updated: 2026-06-01.*
