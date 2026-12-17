# Cadrs CAD SDK

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Rust-2021%20edition-orange.svg)](https://www.rust-lang.org/)
[![Version](https://img.shields.io/badge/version-0.1.2-blue.svg)](Cargo.toml)

> A pure-Rust 2D CAD kernel and SDK: geometry, document model, dimensions & annotations, rendering, constraint solving, and multi-format data exchange.

**Language**: **English** · [简体中文](README.zh-CN.md)

---

## Table of Contents

- [Introduction](#introduction)
- [Feature Highlights](#feature-highlights)
- [Quick Start](#quick-start)
- [Architecture Topology](#architecture-topology)
- [Module Map](#module-map)
- [Cargo Features](#cargo-features)
- [Data Exchange Support Matrix](#data-exchange-support-matrix)
- [Common Tasks](#common-tasks)
- [Documentation Index](#documentation-index)
- [Conventions & Caveats](#conventions--caveats)
- [Build & Test](#build--test)
- [Contributing](#contributing)
- [License](#license)

---

## Introduction

Cadrs (crate name `cadrs`) is a 2D CAD library written in pure Rust. It covers everything from low-level geometric primitives to a document object model, dimensions and annotations, a rendering pipeline, a command/undo system, a geometric constraint solver, and file import/export. All modules are declared and re-exported through the facade [`src/lib.rs`](src/lib.rs), so callers can import only what they need.

- **Language**: Rust (2021 edition)
- **Version**: 0.1.2
- **License**: MIT (see [`LICENSE`](LICENSE))
- **Repository**: <https://github.com/skSuii/Cadrs>

## Feature Highlights

| Area | Capabilities |
|------|--------------|
| Geometry | Points, lines, circles, arcs, ellipses (incl. elliptical arcs), polylines, B-splines, NURBS, gear profiles, involutes, spirals; intersection, distance, convex hull, offset, trim, etc.; boolean operations (`boolean` feature) |
| Document model | `Document` aggregates entities, layers, blocks, and block references; `ObjectId` (UUID) global identifiers; model space / paper space; millimeters by default; all angles in radians |
| Dimensions & annotations | Linear / aligned / angular / arc-length / radial / diametric / ordinate dimensions, leaders, multileaders, text & multiline text, geometric tolerances (GD&T), surface texture, welding symbols, hatch & gradient fills |
| Blocks & parametrization | Block definitions / references, block attributes, dynamic blocks (parameters, actions, visibility states, grips), parameters and expressions |
| Rendering | Viewport transforms, tessellation, software raster backend, SVG backend; optional wgpu-based GPU backend via the `gpu` feature |
| Interactive editing | Selection sets and filters, object snaps (endpoint / midpoint / center / intersection / quadrant / tangent, etc.), grip editing, move / rotate / scale / mirror / array, grid & ortho, linetypes & lineweights, groups |
| Commands & history | `Command` trait, command registry / aliases, interactive commands, macro recording, undo / redo, transactions and snapshots |
| Constraint solving | Coincident, perpendicular, parallel, tangent, horizontal, vertical, equal length, equal radius, symmetric, midpoint, center, fix |
| Data exchange | DXF, SVG, DWG (import), IGES, STEP, EPS, PDF, WMF, PNG / BMP / JPEG / WebP, JSON |
| Misc | R-Tree / quadtree / grid spatial indexes, length & area measurement, layout and plot settings, sheet sets, external references (XRef), extended data (XDATA), OLE objects, performance utilities (object pool, parallel batching) |

## Quick Start

### Requirements

- Rust 1.80 or later (the code uses `std::sync::LazyLock`)
- Cargo

### Installation

Add a path or git dependency to your `Cargo.toml`:

```toml
[dependencies]
cadrs = { path = "path/to/Cadrs", features = ["geometry", "math", "data_structure", "io", "render"] }
```

Default features already include `geometry`, `math`, `data_structure`, `io`, and `render`, so usually this is enough:

```toml
[dependencies]
cadrs = { path = "path/to/Cadrs" }
```

> The package name is `Cadrs`, while the library name (`[lib] name`) is `cadrs`; in code you write `use cadrs::...`.

### Minimal Example

```rust
use cadrs::data_structure::{make_circle, make_line, Document};
use cadrs::geometry::Point;

fn main() {
    // A new document pre-creates the "ModelSpace" and "PaperSpace" layers; default unit is millimeters.
    let mut doc = Document::new("demo".to_string());

    // Prefer the make_* factory functions: they keep EntityType and EntityGeometry in sync.
    let line = make_line(Point::new2d(0.0, 0.0), Point::new2d(100.0, 0.0));
    let circle = make_circle(Point::new2d(50.0, 0.0), 25.0);

    // add_entity returns the entity's ObjectId, usable for lookups, removal, or selection.
    let line_id = doc.add_entity(line);
    doc.add_entity(circle);

    assert_eq!(doc.entity_count(), 2);
    assert!(doc.get_entity(&line_id).is_some());
    assert!(doc.bounding_box().is_some());
}
```

## Architecture Topology

Cadrs is logically organized into five layers: **application & extension**, **interaction & editing**, **annotation objects**, **core model**, and **data exchange & presentation**, with `error` and `math` providing shared infrastructure. The diagram below shows the main layering:

```mermaid
flowchart TB
    subgraph APP["Application & Extension"]
        API["api<br/>plugin framework · CADError"]
        CMD["command<br/>commands · registry · macros"]
        HIST["history<br/>undo/redo · transactions · snapshots"]
        PERF["performance<br/>object pool · parallel batching"]
    end

    subgraph INTERACT["Interaction & Editing"]
        SEL["selection<br/>selection set · filter"]
        SNAP["snap<br/>object snap · Osnap"]
        GRIP["grip_editor<br/>grip editing"]
        EDIT["edit<br/>move · rotate · mirror · array"]
        GRID["grid<br/>grid · ortho"]
        LAYER["layer<br/>layer manager · states · filters"]
        LTY["line_type<br/>linetypes · lineweights"]
        GROUP["group<br/>groups"]
    end

    subgraph ANNOT["Annotation Objects"]
        DIM["dimension<br/>dimensions"]
        TEXT["text<br/>text · MText · styles"]
        GT["geometric_tolerance<br/>GD&T"]
        HATCH["hatch<br/>hatch · gradient"]
        ML["multileader<br/>multileaders"]
        WS["welding_symbol<br/>welding symbols"]
        ST["surface_texture<br/>surface texture"]
        BA["block_attribute<br/>block attributes"]
        DB["dynamic_block<br/>dynamic blocks"]
        PARAM["parameter<br/>parameters & expressions"]
    end

    subgraph CORE["Core Model"]
        DS["data_structure<br/>Document · Entity · Layer · Block"]
        GEO["geometry<br/>point · line · circle · arc · ellipse · splines"]
        MATH["math<br/>Vector2 · Matrix3/4 · Transform2D"]
        CONSTRAINT["constraint<br/>geometric constraint solver"]
        SPATIAL["spatial<br/>R-Tree · quadtree · grid index"]
        MEAS["measurement<br/>distance · angle · area"]
    end

    subgraph EXCHANGE["Data Exchange & Presentation"]
        IO["io<br/>DXF · SVG · DWG · IGES · STEP · PDF · raster"]
        RENDER["render<br/>Viewport · Tessellation · backends"]
        LAYOUT["layout<br/>layout · plot"]
        SHEET["sheet_set<br/>sheet sets"]
        XREF["xref<br/>external references"]
        XDATA["xdata<br/>extended data"]
        OLE["ole<br/>OLE objects"]
    end

    ERR["error<br/>CadError · CadResult"]

    APP --> CORE
    APP --> INTERACT
    INTERACT --> CORE
    ANNOT --> CORE
    EXCHANGE --> CORE
    EXCHANGE --> ANNOT
    CORE --> MATH
    CORE --> ERR
```

> For the full module dependency topology, data-model class diagram, render pipeline, I/O dispatch, command sequence diagram, and source map, see **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** (Chinese: **[docs/zh-CN/ARCHITECTURE.md](docs/zh-CN/ARCHITECTURE.md)**).

## Module Map

All public modules are declared in [`src/lib.rs`](src/lib.rs):

| Module | Responsibility | Key Types |
|--------|----------------|-----------|
| `api` | Public API aggregation: plugin framework & `CADError` | `Plugin`, `PluginRegistry`, `PluginCommand`, `CADError` |
| `block_attribute` | Attribute definitions/instances, block table records, block reference insert entities | `Attribute`, `AttributeDefinition`, `BlockTable`, `InsertEntity` |
| `command` | `Command` trait, command registry/manager, command history & macro recording | `Command`, `CommandManager`, `CommandRegistry`, `CommandHistory` |
| `constraint` | Geometric constraint solver | `GeometricConstraint`, `GeometricSolver`, `ConstraintEntity`, `SolverState` |
| `data_structure` | Document object model (core) | `Document`, `Entity`, `EntityGeometry`, `Layer`, `Block`, `ObjectId` |
| `dimension` | Dimensions and vector stroke decomposition | `LinearDimension`, `AngularDimension`, `RadialDimension`, `DimensionStyle` |
| `dynamic_block` | Dynamic blocks: parameters, actions, visibility states, grips | `DynamicBlock`, `BlockParameter`, `BlockAction`, `DynamicBlockManager` |
| `edit` | Transform tools and entity transform functions | `MoveTool`, `RotateTool`, `MirrorTool`, `ArrayTool`, `Transform2D` |
| `error` | Unified error type plus validation/numeric helpers | `CadError`, `CadResult`, `Validate` |
| `geometric_tolerance` | Geometric tolerances (GB/T 1182, ASME Y14.5 semantics) | `FeatureControlFrame`, `ToleranceFrame`, `DatumReference` |
| `geometry` | Geometric primitives, intersections, geometric algorithms | `Point`, `Line`, `Circle`, `Arc`, `Ellipse`, `Polyline`, `BSpline`, `NURBS` |
| `grid` | Grid generation/snapping and ortho constraints | `Grid`, `GridSettings`, `Ortho`, `OrthoMode` |
| `grip_editor` | Grip definitions, hit testing, drag editing | `Grip`, `GripEditor`, `EntityGrips` |
| `group` | Groups (named collections) | `Group`, `GroupManager` |
| `hatch` | Hatch patterns, boundary paths, gradient fills | `Hatch`, `HatchPattern`, `GradientFill` |
| `history` | Action history, undo/redo, transactions, snapshots | `HistoryManager`, `HistoryAction`, `HistorySnapshot` |
| `io` | File format import/export and format registry | `Importer`, `Exporter`, `UnifiedDataExchange`, `ImporterRegistry`, `ExporterRegistry` |
| `layer` | Layer manager (distinct from `data_structure::Layer`) | `layer::LayerManager`, `layer::Layer`, `LayerFilter`, `LayerStateManager` |
| `layout` | Layouts, paper sizes, plot settings | `Layout`, `LayoutManager`, `PlotSettings`, `Viewport` |
| `line_type` | Linetypes, lineweights, linetype managers | `Linetype`, `LinetypeManager`, `Lineweight` |
| `math` | 2D vectors, matrices, transforms | `Vector2`, `Matrix3`, `Matrix4`, `Transform2D` |
| `measurement` | Distance, angle, area, radius measurements | `MeasurementCalculator`, `DistanceMeasurement`, `AreaMeasurement` |
| `multileader` | Multileader annotation objects | `Multileader`, `MultileaderStyle`, `LeaderLine` |
| `ole` | OLE object embedding descriptors | `OleObject`, `OleManager`, `OleApplication` |
| `parameter` | Parameters, expressions, and constraints for parametric design | `Parameter`, `ParameterExpression`, `ParameterManager` |
| `performance` | Performance utilities: object pool, parallel batching | `ObjectPool`, `SimpleArena`, `ParallelBatcher` |
| `render` | Viewport, tessellation, rendering backends | `Viewport`, `RenderQueue`, `RenderStyle`, `SoftwareRenderer`, `SVGRendererImpl` |
| `selection` | Selection modes, filters, selection manager | `SelectionMode`, `SelectionFilter`, `SelectionManager` |
| `sheet_set` | Sheet set management | `SheetSet`, `Sheet`, `SheetSetManager` |
| `snap` | Object snap and Osnap tracking | `SnapManager`, `SnapType`, `OsnapTracker`, `Snapshot` |
| `spatial` | Spatial indexes | `RTree`, `QuadtreeNode`, `GridIndex`, `SpatialIndexFactory` |
| `surface_texture` | Surface texture annotations | `SurfaceTexture`, `SurfaceTextureAnnotation` |
| `text` | Text, multiline text, text styles | `Text`, `MText`, `TextStyle`, `TextStyleManager`, `TextBuilder` |
| `welding_symbol` | Welding symbol annotations | `WeldingSymbol`, `BasicWeldSymbol`, `WeldReferenceLine` |
| `xdata` | Extended data (XDATA) | `XData`, `XDataSet`, `ExtendedDataRegistry` |
| `xref` | External references | `XrefManager`, `XrefDefinition`, `XrefInstance` |

## Cargo Features

| Feature | Default | Effect |
|---------|---------|--------|
| `geometry` | ✅ | Geometric primitives and algorithms |
| `math` | ✅ | Vectors, matrices, 2D transforms |
| `data_structure` | ✅ | Document and entity model |
| `io` | ✅ | File I/O; also enables the `quick-xml::Error` → `CadError` conversion |
| `render` | ✅ | Rendering engine |
| `api` | ❌ | High-level API aggregation (plugin framework) |
| `performance` | ❌ | Performance utilities |
| `boolean` | ❌ | Polygon boolean operations (`geometry::boolean` module) |
| `constraint` | ❌ | Geometric constraint feature flag |
| `gpu` | ❌ | wgpu-based GPU rendering backend (pulls in the optional `wgpu` dependency) |
| `nurbs` | ❌ | Enables NURBS intersection functions |
| `polyline` | ❌ | Enables polyline intersection functions |
| `ellipse` | ❌ | Enables ellipse intersection functions |

```toml
[dependencies.cadrs]
path = "path/to/Cadrs"
default-features = false
features = ["geometry", "math", "data_structure", "io", "render", "boolean"]
```

> **Status note**: in the current version most modules are not isolated by feature flags (for example, `api`, `performance`, `command`, `constraint` are compiled even in the default configuration). The only flags that actually gate code are: `gpu` (`render::gpu_renderer`), `boolean` (`geometry::boolean`), `io` (error conversion in `error.rs`), and `nurbs` / `polyline` / `ellipse` (some intersection functions in `geometry::intersection`). The "Default" column matches `Cargo.toml`; when planning feature trimming, rely on the actual `#[cfg(feature = ...)]` attributes in the source.

## Data Exchange Support Matrix

| Format | Import | Export | Recommended Entry Point |
|--------|:------:|:------:|-------------------------|
| DXF (ASCII) | ✅ | ✅ | `io::dxf::{import, export}`, `DXFImporter`, `DXFExporter` |
| SVG | ✅ | ✅ | `io::svg::{import, export}`, `SVGImporter`, `SVGExporter` |
| DWG (binary) | ✅ | ❌ | `io::dwg::DWGImporter` |
| IGES / IGS | ✅ | ✅ | `IGESImporter`, `IGESExporter` |
| STEP / STP | ✅ | ✅ | `STEPImporter`, `STEPExporter` |
| EPS | ❌ | ✅ | `io::eps::export` |
| PDF | ❌ | ✅ | `io::pdf::export` |
| WMF | ❌ | ✅ | `io::wmf::export` |
| PNG / BMP / JPEG / WebP | ❌ | ✅ | `io::raster::export(doc, RasterFormat::…)` |
| JSON | ❌ | ✅ | `JSONExporter` (`ExporterRegistry`) |

- For batch dispatch, use `io::importer_impl::ImporterRegistry` (built-in DXF/SVG/DWG/IGES/STEP) and `io::exporter_impl::ExporterRegistry` (built-in DXF/SVG/JSON).
- `io::UnifiedDataExchange` and `io::FormatRegistry` expose a unified abstraction, but the current registration implementation uses the placeholder extension `"unknown"`, so it cannot yet dispatch by extension. In production code, prefer the direct entry points in the table above.

## Common Tasks

### Layers and Entity Ownership

```rust
use cadrs::data_structure::layer::{Color, Layer};
use cadrs::data_structure::{make_line, Document};
use cadrs::geometry::Point;

let mut doc = Document::new("layers".to_string());

let mut walls = Layer::new("Walls".to_string());
walls.set_color(Color { red: 255, green: 64, blue: 0 });
walls.set_line_weight(0.5); // millimeters
let walls_id = doc.add_layer(walls);

let mut line = make_line(Point::new2d(0.0, 0.0), Point::new2d(200.0, 0.0));
line.set_layer_id(walls_id);
doc.add_entity(line);
```

### Importing / Exporting DXF and SVG

```rust
use cadrs::data_structure::{make_line, Document};
use cadrs::geometry::Point;
use cadrs::io::{dxf, svg};

let mut doc = Document::new("exchange".to_string());
doc.add_entity(make_line(Point::new2d(0.0, 0.0), Point::new2d(10.0, 5.0)));

// DXF: text <-> Document
let dxf_text: String = dxf::export(&doc);
let imported = dxf::import(&dxf_text).expect("valid DXF");

// SVG: text export
let svg_text: String = svg::export(&doc).expect("SVG export");
std::fs::write("demo.svg", svg_text).expect("write svg");
```

### Drawing Primitives with the SVG Renderer

```rust
use cadrs::render::svg_renderer::SVGRendererImpl;
use cadrs::render::{RenderStyle, Renderer};

let mut renderer = SVGRendererImpl::new(800, 600);
renderer.clear((255, 255, 255));
renderer.draw_line(0.0, 0.0, 100.0, 50.0, &RenderStyle::default());
let svg_text: String = renderer.get_svg_content();
```

### Object Snap

```rust
use cadrs::data_structure::{make_line, Document};
use cadrs::geometry::Point;
use cadrs::snap::{SnapManager, SnapType};

let mut doc = Document::new("snap".to_string());
doc.add_entity(make_line(Point::new2d(0.0, 0.0), Point::new2d(100.0, 0.0)));

let mut snap = SnapManager::new(); // endpoint/midpoint/center/intersection on by default, radius 10.0
snap.enable_snap_type(SnapType::EndPoint, true);
snap.enable_grid_snapping(false);

let entities: Vec<_> = doc.entities().values().cloned().collect();
if let Some(hit) = snap.snap_point(Point::new2d(2.0, 1.0), &entities, None) {
    println!("snapped {:?} @ {:?}", hit.snap_type, hit.point);
}
```

### Custom Command and Execution

```rust
use cadrs::command::{
    Command, CommandClone, CommandContext, CommandManager, CommandResult,
};
use cadrs::data_structure::{make_circle, Document};
use cadrs::geometry::Point;

#[derive(Clone)]
struct DrawCircle;

impl CommandClone for DrawCircle {
    fn clone_command(&self) -> Box<dyn Command> {
        Box::new(self.clone())
    }
}

impl Command for DrawCircle {
    fn name(&self) -> &str { "circle-demo" }
    fn description(&self) -> &str { "Draw a circle of radius 10 at the origin" }
    fn execute(&self, ctx: &mut CommandContext) -> CommandResult {
        if let Some(doc) = ctx.get_document_mut() {
            doc.add_entity(make_circle(Point::new2d(0.0, 0.0), 10.0));
            CommandResult::Success
        } else {
            CommandResult::Failed("no document".to_string())
        }
    }
    fn undo(&self, _ctx: &mut CommandContext) -> CommandResult { CommandResult::Success }
    fn preview(&self, _ctx: &CommandContext) -> Option<cadrs::data_structure::Entity> { None }
    fn requires_selection(&self) -> bool { false }
    fn get_required_entity_types(&self) -> &[&'static str] { &[] }
    fn is_undoable(&self) -> bool { true }
}

let mut doc = Document::new("commands".to_string());
let mut manager = CommandManager::new();
manager.register_command(DrawCircle);

let mut ctx = CommandContext::new(&mut doc);
let result = manager.execute_command("circle-demo", &mut ctx);
assert!(result.is_success());
```

### Undo / Redo History

```rust
use cadrs::history::{ActionType, HistoryAction, HistoryManager};

let mut history = HistoryManager::new(100);
history.record(HistoryAction::new(
    ActionType::Add,
    vec!["entity-1".to_string()],
    "Add line",
));

assert!(history.can_undo());
if let Some(action) = history.undo() {
    println!("undone: {}", action);
}
assert!(history.can_redo());
```

## Documentation Index

| Document | Description |
|----------|-------------|
| [README.md](README.md) | English README (this file) |
| [README.zh-CN.md](README.zh-CN.md) | Chinese README |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | **Architecture guide**: layered architecture, module dependency topology, data-model class diagram, render pipeline, I/O dispatch, command sequence, source map |
| [docs/zh-CN/ARCHITECTURE.md](docs/zh-CN/ARCHITECTURE.md) | Chinese architecture guide |
| [API.md](API.md) | English API reference (real public interfaces, organized by module) |
| [docs/zh-CN/API.md](docs/zh-CN/API.md) | Chinese API reference |

## Conventions & Caveats

- **Coordinate system**: right-handed Cartesian; model space has y pointing up, screen/pixel space has y pointing down (flipped by `render::Viewport`).
- **Units**: lengths use document units (`Document` defaults to millimeters, see `data_structure::document::Units`); layer lineweights are in millimeters and are not converted with document units.
- **Angles**: geometry and the document model always use **radians** (`Arc`, `Ellipse`, `Transform`, dimension angle fields, etc.); rendering backend drawing methods (e.g. `Renderer::draw_arc`) take degrees. Some standalone annotation types (e.g. `welding_symbol`) store angles as-is; verify before use.
- **Creating entities**: prefer the `data_structure::make_*` factory functions (they match `EntityType` with `EntityGeometry` automatically); when constructing manually you must keep the two consistent.
- **Entities start without a layer**: `Entity::new` sets `layer_id` to `ObjectId::nil()`; call `set_layer_id` to assign a layer (the pre-created `"ModelSpace"` / `"PaperSpace"` layer ids can be obtained via `Document::model_space()` / `document.layers()`).
- **Error types**: the unified error is `cadrs::error::CadError` with alias `CadResult<T>`; `api` also has `api::error::CADError` / `CADResult`; `io` has its own `io::Error`; direct format functions usually return `Result<_, String>`.
- **Serialization**: the document model and most data types derive `serde::Serialize` / `Deserialize` and can be persisted with `serde_json`.
- **Legacy / uncompiled files**: the repository keeps several source files not declared by any `mod` (e.g. `src/mod.rs`, `src/api/cad_api.rs`, `src/geometry/advanced_ops.rs`, `src/data_structure/event_system.rs`). They are **not compiled** and are not part of the public API. See the [source map](docs/ARCHITECTURE.md#11-source-map).
- **Duplicate type names**: `data_structure::Layer` vs `layer::Layer`, `data_structure::SelectionSet` vs `selection::SelectionSet`, `data_structure::TextStyle` vs `text::TextStyle`, `render::SoftwareRenderer` vs `render::render_backend::SoftwareRenderer`, etc., are distinct types. Check your import paths.

## Build & Test

```bash
# Type-check
cargo check

# Run tests
cargo test

# With all features (incl. gpu / boolean, etc.)
cargo test --all-features

# Run the end-to-end dimension integration test
cargo test --test dimension_integration

# Build and open API docs
cargo doc --all-features --open
```

## Contributing

Issues and pull requests are welcome. Before submitting, make sure `cargo check` and the relevant tests pass, and add rustdoc comments for new public APIs.

## License

This project is released under the MIT License; see [LICENSE](LICENSE).

> Note: the `license` field in `Cargo.toml` currently says `Apache-2.0`, which is inconsistent with the `LICENSE` file (MIT). It will be unified to MIT.
