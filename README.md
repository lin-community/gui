# gui

Pure-Lin GPUI-paradigm direct UI core engine and immediate-mode cross-platform GUI library for the [Lin](https://github.com/linlang-dev/lin) programming language.

100% `[pure]` — zero FFI and zero GPU requirements. Built on pure-Lin `lin-community/draw2d` (`>=0.2.2`), `lin-community/font` (`>=0.1.8`), and `lin-community/text` (`>=0.1.4`). Works identically across native and `wasm32-wasi` targets (0 warnings). Supports both the GPUI-paradigm declarative `Div` / `Scene` / `GpuiWindow` / `UniformList` engine with macOS Native Crisp theming and backwards-compatible immediate-mode `UiContext` widgets.

English | [简体中文](README.zh-CN.md)

## Features

- **macOS Native Crisp Theme System (`src/macos_theme.lin`, `src/theme.lin`)**:
  - 42-token `DesignTheme` defaulting to `DesignTheme.MacOsLight()` (`#F5F5F7` sidebar, `#FFFFFF` canvas, `#007AFF` accent, soft layered `ShadowSpec`, `CornerRadii`, `SpacingScale`, `TypographyScale`), plus `MacOsDark()` (Graphite `#1E1E1E`), `AcornForest(dark)`, `LinCyan(dark)`, `EveronObsidian()`, `WithAccent(c)`, and additive `Theme.MacOsLight()` / `Theme.MacOsDark()`.
- **GPUI 6-Primitive `Scene` + Dual Backend (`src/scene.lin`, `src/scene_style.lin`, `src/scene_render.lin`, `src/scene_render_prims.lin`, `src/scene_gpu.lin`)**:
  - 6 primitives (`SceneQuad`, `SceneShadow`, `SceneUnderline`, `SceneMonochromeSprite`, `ScenePolychromeSprite`, `ScenePath`) with `Corners`, `Edges`, `LinearGradient`, scissor clip stack, z-layering (`PushLayer`/`PopLayer`), and `MAX_SCENE_PRIMITIVES = 131_072`.
  - Pure-Lin analytical SDF `SceneSoftwareRenderer` (`RenderScene`, `RenderSceneDirty` with pixel-exact dirty-rect culling) supporting per-corner SDF AA, analytical Gaussian box shadows, wavy underlines, monochrome/polychrome sprites, and anti-aliased paths.
  - `SceneGpuEncoder` packing compact `GpuQuadInstance`, `GpuShadowInstance`, `GpuSpriteInstance`, and scissor `GpuSceneBatch` buffers plus valid instanced `QUAD_SHADOW_WGSL` and `SPRITE_ATLAS_WGSL` shaders.
- **TrueType + CJK Glyph Atlas Bridge (`src/text_atlas.lin`, `src/text_atlas_native.lin`, `src/text_atlas_wasm.lin`)**:
  - `TextSystem` wrapping `font.Font` + Skyline `text.GlyphAtlas` (threaded) and lock-free pure-Lin TrueType atlas (`wasm32-wasi`) with ASCII + CJK wrapping/alignment/ellipsis truncation and zero-asset 5x7 fallback.
- **GPUI Hybrid Architecture (`src/gpui_core.lin`, `src/gpui_focus.lin`, `src/gpui_div.lin`, `src/gpui_layout.lin`, `src/gpui_list.lin`)**:
  - `EntityStore` (generational `EntityId`, `MarkDirty`/`ConsumeDirty`, `ObserverId`), `GpuiWindow` (`BeginFrame` -> `Layout` -> `Prepaint` -> `Paint` -> `Scene`), `FocusTree` + `Keymap` (two-phase Capture -> Bubble dispatch with `StopPropagation` and Tab/Shift-Tab).
  - Declarative Tailwind/GPUI-style `Div` fluent builder + 3-phase `LayoutTree` (`RequestLayout` Flexbox -> `Prepaint` hitboxes/hover/active/`OnClick` -> `Paint`).
  - `UniformListState` + `UniformList` O(visible) virtualized list engine (**100,000 rows in ~3.1 us/frame**).
- **Geometry & Legacy Immediate-Mode Theme (`src/geometry.lin`, `src/theme.lin`)**:
  - `Vec2`, `Rect` (`Intersect`, `Inset`, `Expand`, `Translate`, `Contains`), `EdgeInsets`.
  - `Color` (RGBA8, `0xRRGGBBAA` packing, Porter-Duff straight-alpha blending, `Lerp`, CSS `#RGB`/`#RGBA`/`#RRGGBB`/`#RRGGBBAA` hex parsing).
  - `Theme.Dark()` & `Theme.Light()` presets with customizable accent, spacing, padding, corner radius, font scale, and allocation-free `ThemeRole` lookups.
- **Nested Layout Engine (`src/layout_core.lin`, `src/layout_containers.lin`, `src/layout_cache.lin`)**:
  - `LayoutDir` (`Vertical`, `Horizontal`), `Align` (`Start`, `Center`, `End`, `Stretch`), `SizeSpec` (`Fixed`, `Flex`, `Auto`).
  - `SolveFlexSizes` 1D solver and nested `LayoutStack` supporting `VStack`, `HStack`, `Padding`, `Spacer`, `Grid`, `FlexHStack`, `FlexVStack`, and clipped `Scroll` viewports.
  - Dirty layout cache: unchanged frames replay cached layout operations/deltas without cloning op structs or flex spec lists per hit, automatically invalidating on viewport/size, theme layout-metric, and measured text changes (`InvalidateCache`, `CacheHits`, `CacheMisses`, `CacheInvalidations`).
- **Renderer-Agnostic `DrawList` & Anti-Aliased Software Rasterizer (`src/draw_list.lin`, `src/dirty_rect.lin`, `src/software_surface.lin`, `src/software_render.lin`, `src/software_primitives.lin`)**:
  - `DrawCmd`: `FillRect`, `StrokeRect`, `FillRoundedRect`, `Line`, `Text`, `PushClip`, `PopClip` (kept backwards-compatible); `Commands()` returns a defensive snapshot and `Clone()` deep-copies a draw list.
  - Preallocated `WithCapacity` + `SetLen` + `draw2d@0.2.2` SIMD initialization in `NewWithOptions` / `Resize`, deep-copy `Clone` via `AppendSlice`, and SIMD `ClearAll` / `FillRect` / SWAR `BlendRect` delegation with single outer `fixed` surface views across `RenderWithOptions`, `RenderDirty`, and `RenderWithGlyphBlitter`.
  - Incremental dirty-rectangle redraw API on `SoftwareSurface`: `MarkDirty(rect)` (logical coords scaled by `dpiScale`, merged with >70% full-screen promotion), `DirtyRect()` (accumulated physical bounds), `ClearDirty()`, and `RenderDirty(drawList, bg, dirtyRect) -> I64` (sanitized scissor clip, conservative command bounding-box culling, balanced clip-stack guard).
  - Delegates `FillRoundedRect` and `DrawLine` to `draw2d@0.2.2` SDF anti-aliased `*AA` primitives by default, with `RenderOptions.useAntiAliasing = false` available for pixel-exact legacy rasterization.
  - HiDPI `dpiScale` support (default `1.0`; supports `1.25`, `1.5`, `2.0`, `3.0`, etc., scaling geometry, corner radius, line thickness, scissor clip rects, and font scale).
  - `RenderWithGlyphBlitter` hook for plugging in external glyph rasterizers (such as `lin-community/font`); returning `false` falls back cleanly to the built-in 5x7 ASCII bitmap font.
  - Built-in crisp 5x7 printable ASCII bitmap font (`Font5x7Glyph`, `MeasureText`) sharing the `draw2d` glyph table.
  - Pure-Lin RGBA8888 `SoftwareSurface` with scissor clip stack, alpha blending, `// SAFETY:`-annotated `draw2d` interop, and Netpbm PPM (`P3` / `P6`) export.
- **Immediate-Mode Context & Full Widget Suite (`src/context.lin`, `src/widgets.lin`, `src/widgets_containers.lin`)**:
  - `GuiInput` (pointer, press/release transitions, scroll wheel, keyboard events, text input).
  - `UiContext` (`BeginFrame`/`EndFrame`, FNV-1a scoped widget IDs, hover/active/focus tracking, `Tab`/`Shift+Tab` focus cycling).
  - Widgets: `Label`, `MutedLabel`, `Heading`, `Separator`, `Button`, `PrimaryButton`, `Checkbox`, `RadioButton`, `Slider`, `ProgressBar`, `TextInput`, `Tabs`, `Panel`, `Card`, `ScrollArea`.
- **GPU Backend Tessellation DIP (`src/gpu_backend.lin`)**:
  - `GpuRenderBackend` trait, `GpuVertex`, `GpuDrawBatch`, `GpuDrawData`, and bounded `TessellateDrawList(list, viewportW, viewportH)` (`MAX_GPU_VERTICES = 65536`, `MAX_GPU_INDICES = 262144`, `MAX_GPU_BATCHES = 1024`, `MAX_CORNER_SEGMENTS = 8`), plus `MockGpuRenderBackend`.
- **Platform Hosts & Accessibility (`src/platform_a11y.lin`)**:
  - `WindowHost` (`MockWindowHost` with resize/DPI/focus/title/close state), `ClipboardHost` (`MockClipboardHost`, `MAX_CLIPBOARD_BYTES = 1048576`), UTF-8-safe `ImeInputState` (`MAX_IME_PREEDIT_BYTES = 1024`, `Start`/`SetPreedit`/`MoveCaretLeft`/`MoveCaretRight`/`Commit`/`Cancel`/`ComposeText`), and `AccessibilityTree` (`A11yRole`, `A11yNode`, `MAX_A11Y_NODES = 4096`, `SetFocus`/`FocusNext`/`FocusPrev`/hit-testing).

## Dependencies

| Package | Version | Pure | Reused for |
| :--- | :--- | :--- | :--- |
| `lin-community/draw2d` | `>=0.2.2` | yes | SIMD `ClearAll`/`FillRect`/SWAR `BlendRect`, SDF anti-aliased rounded rects & lines (`*AA`), 5x7 font glyph table/lookup, RGBA pack/unpack and Porter-Duff alpha blend, Netpbm P3/P6 PPM exporters |
| `lin-community/font` | `>=0.1.8` | yes | TrueType (`glyf`/`loca`/`cmap`) parsing and anti-aliased glyph rasterization |
| `lin-community/text` | `>=0.1.4` | yes | Unicode/CJK text layout, line wrapping, alignment, and Skyline `GlyphAtlas` caching |

`gui` keeps its own public API, theme/layout semantics, `DrawList` command stream, GPUI `Scene`/`Div`/`UniformList` engine, and floating-point `SoftwareSurface` rasterizer; shared helpers are wrapped transparently.

## Installation

Requires Lin `>= 0.22.0-rc.1`.

```toml
[dependencies]
"lin-community/gui" = "0.3.0"
```

```bash
lin fetch
```

## Quick Start

See [examples/pocket_hud.lin](examples/pocket_hud.lin) for a full HiDPI handheld HUD example.

```lin
import draw2d
import gui

pub fun Main() -> I64 {
	let theme = gui.Theme.Dark().WithCornerRadius(8.0)
	let ui = gui.UiContext.WithTheme(320.0, 200.0, theme)
	var darkMode = true
	var volume = 0.65
	var query = "Lin"
	var activeTab = 0
	let tabs: List[String] = ["Overview", "Settings"]

	ui.BeginFrame(gui.GuiInput.New())
	ui.BeginPadding(gui.EdgeInsets.All(10.0))
	ui.BeginPanel("Control Center", 180.0)
	_ = ui.Heading("Pure-Lin GUI")
	activeTab = ui.Tabs("main", tabs, activeTab)
	darkMode = ui.Checkbox("Dark Mode", darkMode)
	volume = ui.Slider("Volume", volume, 0.0, 1.0)
	_ = ui.ProgressBar(volume)
	query = ui.TextInput("search", query, "Type here...")
	if ui.PrimaryButton("Apply") {
		Println("Applied!")
	}
	_ = ui.EndPanel()
	_ = ui.EndLayout()
	let drawList = ui.EndFrame()

	// Render at 2x HiDPI with AA enabled and optional external glyph blitter hook
	var surface = gui.SoftwareSurface.NewWithOptions(640, 400, theme.background, gui.RenderOptions.WithDpiScale(2.0))
	surface.RenderWithGlyphBlitter(drawList, (var dst: draw2d.SurfaceRgba, x: I64, y: I64, text: String, color: U32, scale: I64) => {
		_ = dst
		_ = x
		_ = y
		_ = text
		_ = color
		_ = scale
		false // fallback to built-in 5x7 font; plug in lin-community/font here
	})
	// Incremental redraw example (logical rect scaled internally by dpiScale)
	surface.MarkDirty(gui.Rect.New(200.0, 0.0, 120.0, 40.0))
	let dirty = surface.DirtyRect()
	_ = surface.RenderDirty(drawList, theme.background, dirty)
	surface.ClearDirty()
	let ppm = surface.ToPpmP6()
	Println("Rendered commands: ${drawList.Len()}, PPM bytes: ${ppm.Len()}")
	0
}
```

## Performance Baselines

`src/gui_bench_test.lin` adds four 800×600 `@Bench` cases covering surface allocation/init, SIMD clear, full dashboard rasterization (~120 commands), and dirty-rect partial redraw (`120x40` status bar patch). `src/gui_test.lin` retains the 320×240 layout replay, frame build, and raster benchmarks.

```bash
lin bench . --samples 5 --time 200ms
```

Measured on Apple Silicon (`aarch64-macos`) with [Lin](https://github.com/linlang-dev/lin) `0.22.0-rc.1` (`lin bench . --opt speed --samples 5 --time 200ms`):

| Benchmark | `0.2.2` Median | `0.2.3` Median | Speedup | `0.2.3` Throughput / Note | B/op | allocs/op |
| :--- | ---: | ---: | ---: | :--- | ---: | ---: |
| `BenchGuiSurfaceNew800x600` | 226.7 us | 131.5 us | 1.72× | 13.60 GB/s | 1.8 MB | 3 |
| `BenchGuiClear800x600` | 28.1 us | 27.8 us | 1.01× | 64.31 GB/s | 0 B | 0 |
| `BenchGuiRenderFull800x600` | 930.9 us | 895.2 us | 1.04× | 2.00 GB/s | 0 B | 0 |
| `BenchGuiRenderDirtyPatch800x600` | 20.9 us | 15.5 us | 1.35× | 1.16 GB/s (**57.8×** faster than full) | 0 B | 0 |
| `BenchGuiLayoutReplayCached` | 3.9 us | 2.6 us | 1.50× | — | 0 B | 0 |
| `BenchGuiLayoutReplayUncached` | 7.6 us | 7.3 us | 1.04× | — | 462 B | 10 |
| `BenchGuiFrameBuild` | 8.6 us | 6.2 us | 1.39× | `43 → 6` allocs (**7.2×** fewer) | 2.8 KB | 6 |
| `BenchGuiFrameBuildInto` | — | 5.7 us | 1.51× | `EndFrameInto` reusable `DrawList` | 75 B | 3 |
| `BenchGuiFrameBuildUncached` | 10.3 us | 8.0 us | 1.29× | `45 → 8` allocs (**5.6×** fewer) | 2.9 KB | 8 |
| `BenchGuiSoftwareRaster` | 139.1 us | 132.9 us | 1.05× | 2.15 GB/s | 0 B | 0 |

`0.2.3` adds zero-key-allocation `scale1`/`scale2` fast paths in `TextMeasureCache`, zero-alloc tagged widget ID hashing (`HashWidgetIdTagged`), stack-formatted `FormatDecimal1` and `.rodata` `ProgressBar` percent labels, single-alloc `DrawList.Clone`/`Commands` plus `UiContext.EndFrameInto(var dst: DrawList)`, specialized zero-struct `LayoutStack` replay paths, fast AABB dirty-rect culling, and unclipped 1× glyph fast blitting (zero new `unsafe`; all 14 existing `draw2d.SurfaceRgba.FromRaw` / `SetLen` sites remain `// SAFETY:`-annotated).

## Known Limitations

- `dirtyRect` tracks a single merged AABB union (promoting to full surface above 70% area); updates in opposite corners merge into a larger bounding box.
- When using `RenderWithGlyphBlitter`, callbacks must draw only through the provided `var draw2d.SurfaceRgba` argument and must not alias the owning `SoftwareSurface`.
- Surface dimensions are capped at `16384` per side and `67_108_864` total pixels; oversized or non-positive sizes produce an empty `0x0` surface.

## License

Apache-2.0
