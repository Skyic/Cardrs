# Cadrs CAD SDK

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Rust-2021%20edition-orange.svg)](https://www.rust-lang.org/)
[![Version](https://img.shields.io/badge/version-0.1.2-blue.svg)](Cargo.toml)

> 纯 Rust 实现的二维 CAD 内核与 SDK：几何建模、文档模型、标注注释、渲染、约束求解与多格式数据交换。

**语言 / Language**：[English](README.md) · **简体中文**

---

## 目录

- [简介](#简介)
- [特性一览](#特性一览)
- [快速开始](#快速开始)
- [架构拓扑](#架构拓扑)
- [模块地图](#模块地图)
- [功能开关（Cargo Features）](#功能开关cargo-features)
- [数据交换支持矩阵](#数据交换支持矩阵)
- [常用任务示例](#常用任务示例)
- [文档索引](#文档索引)
- [约定与注意事项](#约定与注意事项)
- [构建与测试](#构建与测试)
- [贡献](#贡献)
- [许可证](#许可证)

---

## 简介

Cadrs（crate 名 `cadrs`）是一个用纯 Rust 编写的二维 CAD 库，提供从底层几何图元到文档对象模型、标注注释、渲染管线、命令/撤销系统、约束求解和文件读写的完整能力。SDK 采用模块化设计，所有模块通过统一的门面 [`src/lib.rs`](src/lib.rs) 导出，调用者可以按需引入。

- **语言**：Rust（2021 edition）
- **版本**：0.1.2
- **许可**：MIT（见 [`LICENSE`](LICENSE)）
- **仓库**：<https://github.com/skSuii/Cadrs>

## 特性一览

| 领域 | 能力 |
|------|------|
| 几何建模 | 点、直线、圆、圆弧、椭圆（含椭圆弧）、多段线、B 样条、NURBS、齿轮齿廓、渐开线、螺旋线；求交、距离、凸包、偏移、修剪等算法；布尔运算（`boolean` 特性） |
| 文档模型 | `Document` 聚合实体、图层、块与块参照；`ObjectId`（UUID）全局标识；模型空间/图纸空间；单位为毫米（默认），角度一律弧度 |
| 标注与注释 | 线性/对齐/角度/弧长/半径/直径/坐标标注、引线、多重引线、文字与多行文字、几何公差（GD&T）、表面纹理、焊接符号、图案填充与渐变填充 |
| 块与参数化 | 块定义/块参照、块属性、动态块（参数、动作、可见性状态、夹点）、参数与表达式 |
| 渲染 | 视口变换、细分（Tessellation）、软件光栅后端、SVG 后端；`gpu` 特性启用基于 wgpu 的 GPU 后端 |
| 交互编辑 | 选择集与选择过滤器、对象捕捉（端点/中点/圆心/交点/象限点/切点等）、夹点编辑、移动/旋转/缩放/镜像/阵列、栅格与正交、线型与线宽、编组 |
| 命令与历史 | `Command` trait、命令注册表/别名、交互式命令、宏录制、撤销/重做、事务与快照 |
| 约束求解 | 重合、垂直、平行、相切、水平、竖直、等长、等半径、对称、中点、中心、固定 |
| 数据交换 | DXF、SVG、DWG（导入）、IGES、STEP、EPS、PDF、WMF、PNG/BMP/JPEG/WebP、JSON |
| 其他 | R-Tree / 四叉树 / 网格空间索引、尺寸与面积测量、布局与打印设置、图纸集、外部参照（XRef）、扩展数据（XDATA）、OLE 对象、性能工具（对象池、并行批处理） |

## 快速开始

### 环境要求

- Rust 1.80 或更高版本（代码使用了 `std::sync::LazyLock`）
- Cargo

### 安装

在 `Cargo.toml` 中添加路径依赖或 git 依赖：

```toml
[dependencies]
cadrs = { path = "path/to/Cadrs", features = ["geometry", "math", "data_structure", "io", "render"] }
```

默认特性已经包含 `geometry`、`math`、`data_structure`、`io`、`render`，因此通常只需：

```toml
[dependencies]
cadrs = { path = "path/to/Cadrs" }
```

> 包名是 `Cadrs`，但库名（`[lib] name`）为 `cadrs`，在代码中写作 `use cadrs::...`。

### 最小示例

```rust
use cadrs::data_structure::{make_circle, make_line, Document};
use cadrs::geometry::Point;

fn main() {
    // 新建文档：自动预置 "ModelSpace" 与 "PaperSpace" 两个图层，默认单位毫米。
    let mut doc = Document::new("demo".to_string());

    // 推荐使用 make_* 工厂函数构造实体，它们会自动把 EntityGeometry 与 EntityType 配对。
    let line = make_line(Point::new2d(0.0, 0.0), Point::new2d(100.0, 0.0));
    let circle = make_circle(Point::new2d(50.0, 0.0), 25.0);

    // add_entity 返回实体的 ObjectId，可直接用于后续查询、删除或选择。
    let line_id = doc.add_entity(line);
    doc.add_entity(circle);

    assert_eq!(doc.entity_count(), 2);
    assert!(doc.get_entity(&line_id).is_some());
    assert!(doc.bounding_box().is_some());
}
```

## 架构拓扑

Cadrs 在逻辑上分为五层：**应用与扩展层**、**交互与编辑层**、**标注与注释对象层**、**核心模型层**、**数据交换与呈现层**，由 `error` 与 `math` 提供公共基础设施。下图展示各模块之间的主要分层关系：

```mermaid
flowchart TB
    subgraph APP["应用与扩展层"]
        API["api<br/>插件框架 · CADError"]
        CMD["command<br/>命令 · 注册表 · 宏录制"]
        HIST["history<br/>撤销重做 · 事务 · 快照"]
        PERF["performance<br/>对象池 · 并行批处理"]
    end

    subgraph INTERACT["交互与编辑层"]
        SEL["selection<br/>选择集 · 选择过滤器"]
        SNAP["snap<br/>对象捕捉 · Osnap"]
        GRIP["grip_editor<br/>夹点编辑"]
        EDIT["edit<br/>移动 · 旋转 · 镜像 · 阵列"]
        GRID["grid<br/>栅格 · 正交"]
        LAYER["layer<br/>图层管理器 · 状态 · 过滤"]
        LTY["line_type<br/>线型 · 线宽"]
        GROUP["group<br/>编组"]
    end

    subgraph ANNOT["标注与注释对象层"]
        DIM["dimension<br/>尺寸标注"]
        TEXT["text<br/>文字 · 多行文字 · 样式"]
        GT["geometric_tolerance<br/>几何公差"]
        HATCH["hatch<br/>图案填充 · 渐变"]
        ML["multileader<br/>多重引线"]
        WS["welding_symbol<br/>焊接符号"]
        ST["surface_texture<br/>表面纹理"]
        BA["block_attribute<br/>块属性"]
        DB["dynamic_block<br/>动态块"]
        PARAM["parameter<br/>参数与表达式"]
    end

    subgraph CORE["核心模型层"]
        DS["data_structure<br/>Document · Entity · Layer · Block"]
        GEO["geometry<br/>点 · 线 · 圆 · 弧 · 椭圆 · 样条"]
        MATH["math<br/>Vector2 · Matrix3/4 · Transform2D"]
        CONSTRAINT["constraint<br/>几何约束求解"]
        SPATIAL["spatial<br/>R-Tree · 四叉树 · 网格索引"]
        MEAS["measurement<br/>距离 · 角度 · 面积"]
    end

    subgraph EXCHANGE["数据交换与呈现层"]
        IO["io<br/>DXF · SVG · DWG · IGES · STEP · PDF · 光栅"]
        RENDER["render<br/>Viewport · Tessellation · 后端"]
        LAYOUT["layout<br/>布局 · 打印"]
        SHEET["sheet_set<br/>图纸集"]
        XREF["xref<br/>外部参照"]
        XDATA["xdata<br/>扩展数据"]
        OLE["ole<br/>OLE 对象"]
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

> 更完整的模块依赖拓扑图、数据模型类图、渲染管线图、I/O 分派图与命令执行时序图见 **[docs/zh-CN/ARCHITECTURE.md](docs/zh-CN/ARCHITECTURE.md)**（英文版：[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)）。

## 模块地图

所有公开模块均由 [`src/lib.rs`](src/lib.rs) 声明：

| 模块 | 职责 | 主要类型 |
|------|------|----------|
| `api` | 对外 API 聚合：插件框架与 `CADError` | `Plugin`, `PluginRegistry`, `PluginCommand`, `CADError` |
| `block_attribute` | 块属性定义/实例、块表记录、块参照插入实体 | `Attribute`, `AttributeDefinition`, `BlockTable`, `InsertEntity` |
| `command` | 命令 trait、命令注册表/管理器、命令历史与宏录制 | `Command`, `CommandManager`, `CommandRegistry`, `CommandHistory` |
| `constraint` | 几何约束求解器 | `GeometricConstraint`, `GeometricSolver`, `ConstraintEntity`, `SolverState` |
| `data_structure` | 文档对象模型（核心） | `Document`, `Entity`, `EntityGeometry`, `Layer`, `Block`, `ObjectId` |
| `dimension` | 尺寸标注与矢量笔画分解 | `LinearDimension`, `AngularDimension`, `RadialDimension`, `DimensionStyle` |
| `dynamic_block` | 动态块：参数、动作、可见性状态、夹点 | `DynamicBlock`, `BlockParameter`, `BlockAction`, `DynamicBlockManager` |
| `edit` | 变换工具与实体变换函数 | `MoveTool`, `RotateTool`, `MirrorTool`, `ArrayTool`, `Transform2D` |
| `error` | 统一错误类型与校验/数值辅助 | `CadError`, `CadResult`, `Validate` |
| `geometric_tolerance` | 几何公差（GB/T 1182、ASME Y14.5 语义） | `FeatureControlFrame`, `ToleranceFrame`, `DatumReference` |
| `geometry` | 几何图元、求交与几何算法 | `Point`, `Line`, `Circle`, `Arc`, `Ellipse`, `Polyline`, `BSpline`, `NURBS` |
| `grid` | 栅格生成/捕捉与正交约束 | `Grid`, `GridSettings`, `Ortho`, `OrthoMode` |
| `grip_editor` | 夹点定义、命中检测与拖拽编辑 | `Grip`, `GripEditor`, `EntityGrips` |
| `group` | 编组（命名集合） | `Group`, `GroupManager` |
| `hatch` | 图案填充、边界路径与渐变填充 | `Hatch`, `HatchPattern`, `GradientFill` |
| `history` | 操作历史、撤销/重做、事务与快照 | `HistoryManager`, `HistoryAction`, `HistorySnapshot` |
| `io` | 文件格式导入导出与格式注册 | `Importer`, `Exporter`, `UnifiedDataExchange`, `ImporterRegistry`, `ExporterRegistry` |
| `layer` | 图层管理器（与 `data_structure::Layer` 不同） | `layer::LayerManager`, `layer::Layer`, `LayerFilter`, `LayerStateManager` |
| `layout` | 布局、图纸规格与打印设置 | `Layout`, `LayoutManager`, `PlotSettings`, `Viewport` |
| `line_type` | 线型、线宽与线型管理 | `Linetype`, `LinetypeManager`, `Lineweight` |
| `math` | 二维向量、矩阵与变换 | `Vector2`, `Matrix3`, `Matrix4`, `Transform2D` |
| `measurement` | 距离、角度、面积、半径等测量 | `MeasurementCalculator`, `DistanceMeasurement`, `AreaMeasurement` |
| `multileader` | 多重引线注释对象 | `Multileader`, `MultileaderStyle`, `LeaderLine` |
| `ole` | OLE 对象嵌入描述 | `OleObject`, `OleManager`, `OleApplication` |
| `parameter` | 参数化设计的参数、表达式与约束 | `Parameter`, `ParameterExpression`, `ParameterManager` |
| `performance` | 性能工具：对象池、并行批处理 | `ObjectPool`, `SimpleArena`, `ParallelBatcher` |
| `render` | 视口、细分、渲染后端 | `Viewport`, `RenderQueue`, `RenderStyle`, `SoftwareRenderer`, `SVGRendererImpl` |
| `selection` | 选择模式、过滤器与选择管理器 | `SelectionMode`, `SelectionFilter`, `SelectionManager` |
| `sheet_set` | 图纸集管理 | `SheetSet`, `Sheet`, `SheetSetManager` |
| `snap` | 对象捕捉与 Osnap 跟踪 | `SnapManager`, `SnapType`, `OsnapTracker`, `Snapshot` |
| `spatial` | 空间索引 | `RTree`, `QuadtreeNode`, `GridIndex`, `SpatialIndexFactory` |
| `surface_texture` | 表面纹理标注 | `SurfaceTexture`, `SurfaceTextureAnnotation` |
| `text` | 文字、多行文字与文字样式 | `Text`, `MText`, `TextStyle`, `TextStyleManager`, `TextBuilder` |
| `welding_symbol` | 焊接符号标注 | `WeldingSymbol`, `BasicWeldSymbol`, `WeldReferenceLine` |
| `xdata` | 扩展数据（XDATA） | `XData`, `XDataSet`, `ExtendedDataRegistry` |
| `xref` | 外部参照 | `XrefManager`, `XrefDefinition`, `XrefInstance` |

## 功能开关（Cargo Features）

| 特性 | 默认 | 作用 |
|------|------|------|
| `geometry` | ✅ | 几何图元与算法 |
| `math` | ✅ | 向量、矩阵与二维变换 |
| `data_structure` | ✅ | 文档与实体模型 |
| `io` | ✅ | 文件读写；同时启用 `quick-xml::Error` 到 `CadError` 的转换 |
| `render` | ✅ | 渲染引擎 |
| `api` | ❌ | 高层 API 聚合（插件框架） |
| `performance` | ❌ | 性能工具 |
| `boolean` | ❌ | 多边形布尔运算（`geometry::boolean` 模块） |
| `constraint` | ❌ | 几何约束特性标记 |
| `gpu` | ❌ | 基于 `wgpu` 的 GPU 渲染后端（会引入可选依赖 `wgpu`） |
| `nurbs` | ❌ | 启用 NURBS 求交函数 |
| `polyline` | ❌ | 启用多段线求交函数 |
| `ellipse` | ❌ | 启用椭圆求交函数 |

```toml
[dependencies.cadrs]
path = "path/to/Cadrs"
default-features = false
features = ["geometry", "math", "data_structure", "io", "render", "boolean"]
```

> **现状说明**：当前版本中多数模块并不受特性开关隔离（例如 `api`、`performance`、`command`、`constraint` 等在默认配置下也会编译）。真正生效的门控只有：`gpu`（`render::gpu_renderer`）、`boolean`（`geometry::boolean`）、`io`（`error` 中的错误转换）以及 `nurbs` / `polyline` / `ellipse`（`geometry::intersection` 中的部分求交函数）。上表"默认"列与 `Cargo.toml` 保持一致，规划特性裁剪时请以源码中的 `#[cfg(feature = ...)]` 为准。

## 数据交换支持矩阵

| 格式 | 导入 | 导出 | 推荐入口 |
|------|:----:|:----:|----------|
| DXF（ASCII） | ✅ | ✅ | `io::dxf::{import, export}`、`DXFImporter`、`DXFExporter` |
| SVG | ✅ | ✅ | `io::svg::{import, export}`、`SVGImporter`、`SVGExporter` |
| DWG（二进制） | ✅ | ❌ | `io::dwg::DWGImporter` |
| IGES / IGS | ✅ | ✅ | `IGESImporter`、`IGESExporter` |
| STEP / STP | ✅ | ✅ | `STEPImporter`、`STEPExporter` |
| EPS | ❌ | ✅ | `io::eps::export` |
| PDF | ❌ | ✅ | `io::pdf::export` |
| WMF | ❌ | ✅ | `io::wmf::export` |
| PNG / BMP / JPEG / WebP | ❌ | ✅ | `io::raster::export(doc, RasterFormat::…)` |
| JSON | ❌ | ✅ | `JSONExporter`（`ExporterRegistry`） |

- 批量分派可使用 `io::importer_impl::ImporterRegistry`（内置 DXF/SVG/DWG/IGES/STEP）与 `io::exporter_impl::ExporterRegistry`（内置 DXF/SVG/JSON）。
- `io::UnifiedDataExchange` 与 `io::FormatRegistry` 已提供统一抽象，但当前注册实现使用占位扩展名 `"unknown"`，尚不能按扩展名正确分派；生产代码请优先使用上表中的直接入口。

## 常用任务示例

### 图层与实体归属

```rust
use cadrs::data_structure::layer::{Color, Layer};
use cadrs::data_structure::{make_line, Document};
use cadrs::geometry::Point;

let mut doc = Document::new("layers".to_string());

let mut walls = Layer::new("Walls".to_string());
walls.set_color(Color { red: 255, green: 64, blue: 0 });
walls.set_line_weight(0.5); // 单位：毫米
let walls_id = doc.add_layer(walls);

let mut line = make_line(Point::new2d(0.0, 0.0), Point::new2d(200.0, 0.0));
line.set_layer_id(walls_id);
doc.add_entity(line);
```

### 导入 / 导出 DXF 与 SVG

```rust
use cadrs::data_structure::{make_line, Document};
use cadrs::geometry::Point;
use cadrs::io::{dxf, svg};

let mut doc = Document::new("exchange".to_string());
doc.add_entity(make_line(Point::new2d(0.0, 0.0), Point::new2d(10.0, 5.0)));

// DXF：文本 <-> Document
let dxf_text: String = dxf::export(&doc);
let imported = dxf::import(&dxf_text).expect("valid DXF");

// SVG：文本导出
let svg_text: String = svg::export(&doc).expect("SVG export");
std::fs::write("demo.svg", svg_text).expect("write svg");
```

### 使用 SVG 渲染后端绘制图元

```rust
use cadrs::render::svg_renderer::SVGRendererImpl;
use cadrs::render::{RenderStyle, Renderer};

let mut renderer = SVGRendererImpl::new(800, 600);
renderer.clear((255, 255, 255));
renderer.draw_line(0.0, 0.0, 100.0, 50.0, &RenderStyle::default());
let svg_text: String = renderer.get_svg_content();
```

### 对象捕捉

```rust
use cadrs::data_structure::{make_line, Document};
use cadrs::geometry::Point;
use cadrs::snap::{SnapManager, SnapType};

let mut doc = Document::new("snap".to_string());
doc.add_entity(make_line(Point::new2d(0.0, 0.0), Point::new2d(100.0, 0.0)));

let mut snap = SnapManager::new(); // 默认启用端点/中点/圆心/交点捕捉，捕捉半径 10.0
snap.enable_snap_type(SnapType::EndPoint, true);
snap.enable_grid_snapping(false);

let entities: Vec<_> = doc.entities().values().cloned().collect();
if let Some(hit) = snap.snap_point(Point::new2d(2.0, 1.0), &entities, None) {
    println!("捕捉到 {:?} @ {:?}", hit.snap_type, hit.point);
}
```

### 自定义命令并执行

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
    fn description(&self) -> &str { "在原点绘制一个半径为 10 的圆" }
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

### 撤销 / 重做历史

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
    println!("已撤销: {}", action);
}
assert!(history.can_redo());
```

## 文档索引

| 文档 | 说明 |
|------|------|
| [README.md](README.md) | 英文 README |
| [README.zh-CN.md](README.zh-CN.md) | 中文 README（本文件） |
| [docs/zh-CN/ARCHITECTURE.md](docs/zh-CN/ARCHITECTURE.md) | **中文架构文档**：分层架构、模块依赖拓扑、数据模型类图、渲染管线、I/O 分派、命令时序、源码地图 |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | 英文架构文档 |
| [API.md](API.md) | 英文 API 参考（按模块整理的真实公开接口） |
| [docs/zh-CN/API.md](docs/zh-CN/API.md) | **中文 API 参考** |

## 约定与注意事项

- **坐标系**：右手直角坐标系，模型空间 y 轴向上；屏幕/像素坐标 y 轴向下（由 `render::Viewport` 翻转）。
- **单位**：长度使用文档单位（`Document` 默认毫米，见 `data_structure::document::Units`）；线宽在图层中以毫米计，不随文档单位换算。
- **角度**：库内几何与文档模型一律使用**弧度**（`Arc`、`Ellipse`、`Transform`、`Dimension` 的角度字段等）；渲染后端的绘制接口（如 `Renderer::draw_arc`）使用角度制。部分独立注释类型（如 `welding_symbol`）按原样保存角度，使用前请确认。
- **实体创建**：推荐使用 `data_structure::make_*` 工厂函数（自动匹配 `EntityType` 与 `EntityGeometry`）；手工构造时需自行保证两者一致。
- **实体默认无图层**：`Entity::new` 生成的 `layer_id` 为 `ObjectId::nil()`，需要调用 `set_layer_id` 归属到图层（新建文档预置的 `"ModelSpace"` / `"PaperSpace"` 图层 id 可通过 `Document::model_space()` / `document.layers()` 获取）。
- **错误类型**：统一错误为 `cadrs::error::CadError`，结果别名为 `CadResult<T>`；`api` 模块另有 `api::error::CADError` / `CADResult`；`io` 模块有独立的 `io::Error`；各格式直接函数多返回 `Result<_, String>`。
- **序列化**：文档模型与大多数数据类型均派生 `serde::Serialize` / `Deserialize`，可通过 `serde_json` 持久化。
- **遗留/未编译文件**：仓库中保留了若干未被任何 `mod` 声明的源文件（如 `src/mod.rs`、`src/api/cad_api.rs`、`src/geometry/advanced_ops.rs`、`src/data_structure/event_system.rs` 等），它们**不参与编译**，不属于公开 API。详见架构文档的[源码地图](docs/zh-CN/ARCHITECTURE.md#11-源码地图)。
- **重复类型名**：`data_structure::Layer` 与 `layer::Layer`、`data_structure::SelectionSet` 与 `selection::SelectionSet`、`data_structure::TextStyle` 与 `text::TextStyle`、`render::SoftwareRenderer` 与 `render::render_backend::SoftwareRenderer` 等是彼此独立的类型，使用时请确认导入路径。

## 构建与测试

```bash
# 编译检查
cargo check

# 运行测试
cargo test

# 启用全部特性（含 gpu / boolean 等）
cargo test --all-features

# 运行标注端到端集成测试
cargo test --test dimension_integration

# 生成并打开 API 文档
cargo doc --all-features --open
```

## 贡献

欢迎提交 Issue 与 Pull Request。提交前请确保 `cargo check` 与相关测试通过，并为新公开 API 补充 rustdoc 注释。

## 许可证

本项目基于 MIT 许可证发布，详见 [LICENSE](LICENSE)。

> 注：`Cargo.toml` 中的 `license` 字段当前写为 `Apache-2.0`，与 `LICENSE` 文件内容（MIT）不一致，后续将统一为 MIT。
