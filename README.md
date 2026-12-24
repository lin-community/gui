# gui

Pure-Lin, renderer-agnostic immediate-mode cross-platform GUI library for the [Lin](https://github.com/linlang-dev/lin) programming language.

100% `[pure]` — zero FFI and zero GPU requirements. The only dependency is the pure-Lin `lin-community/draw2d` (`>=0.2.0`) package, which provides SDF anti-aliased primitives (`FillRoundedRectAA`, `DrawLineAA`), the shared 5x7 bitmap font, RGBA color/alpha-blend helpers, and Netpbm PPM exporters. Works identically across native, `wasm32-wasi`, and `js` targets. Forward recorded `DrawList` commands to OpenGL, Vulkan, SDL3, Raylib, or HTML5 Canvas2D, or rasterize directly into RGBA pixels using the built-in `SoftwareSurface`.

English | [中文](README.zh-CN.md)

## Features

- **Geometry & Theme (`src/geometry.lin`, `src/theme.lin`)**:
  - `Vec2`, `Rect` (`Intersect`, `Inset`, `Expand`, `Translate`, `Contains`), `EdgeInsets`.
  - `Color` (RGBA8, `0xRRGGBBAA` packing, Porter-Duff straight-alpha blending, `Lerp`, CSS `#RGB`/`#RGBA`/`#RRGGBB`/`#RRGGBBAA` hex parsing).
  - `Theme.Dark()` & `Theme.Light()` presets with customizable accent, spacing, padding, corner radius, font scale, and allocation-free `ThemeRole` lookups.
- **Nested Layout Engine (`src/layout_core.lin`, `src/layout_containers.lin`, `src/layout_cache.lin`)**:
  - `LayoutDir` (`Vertical`, `Horizontal`), `Align` (`Start`, `Center`, `End`, `Stretch`), `SizeSpec` (`Fixed`, `Flex`, `Auto`).
  - `SolveFlexSizes` 1D solver and nested `LayoutStack` supporting `VStack`, `HStack`, `Padding`, `Spacer`, `Grid`, `FlexHStack`, `FlexVStack`, and clipped `Scroll` viewports.
  - Dirty layout cache: unchanged frames replay cached layout operations/deltas without cloning op structs or flex spec lists per hit, automatically invalidating on viewport/size, theme layout-metric, and measured text changes (`InvalidateCache`, `CacheHits`, `CacheMisses`, `CacheInvalidations`).
- **Renderer-Agnostic `DrawList` & Anti-Aliased Software Rasterizer (`src/draw_list.lin`, `src/software_surface.lin`)**:
  - `DrawCmd`: `FillRect`, `StrokeRect`, `FillRoundedRect`, `Line`, `Text`, `PushClip`, `PopClip` (kept backwards-compatible); `Commands()` returns a defensive snapshot and `Clone()` deep-copies a draw list.
  - Delegates `FillRoundedRect` and `DrawLine` to `draw2d@0.2.0` SDF anti-aliased `*AA` primitives by default, with `RenderOptions.useAntiAliasing = false` available for pixel-exact legacy rasterization.
  - HiDPI `dpiScale` support (default `1.0`; supports `1.25`, `1.5`, `2.0`, `3.0`, etc., scaling geometry, corner radius, line thickness, scissor clip rects, and font scale).
  - `RenderWithGlyphBlitter` hook for plugging in external glyph rasterizers (such as `lin-community/font`); returning `false` falls back cleanly to the built-in 5x7 ASCII bitmap font.
  - Built-in crisp 5x7 printable ASCII bitmap font (`Font5x7Glyph`, `MeasureText`) sharing the `draw2d` glyph table.
  - Pure-Lin RGBA8888 `SoftwareSurface` with scissor clip stack, alpha blending, `// SAFETY:`-annotated `draw2d` interop, and Netpbm PPM (`P3` / `P6`) export.
- **Immediate-Mode Context & Full Widget Suite (`src/context.lin`, `src/widgets.lin`, `src/widgets_containers.lin`)**:
  - `GuiInput` (pointer, press/release transitions, scroll wheel, keyboard events, text input).
  - `UiContext` (`BeginFrame`/`EndFrame`, FNV-1a scoped widget IDs, hover/active/focus tracking, `Tab`/`Shift+Tab` focus cycling).
  - Widgets: `Label`, `MutedLabel`, `Heading`, `Separator`, `Button`, `PrimaryButton`, `Checkbox`, `RadioButton`, `Slider`, `ProgressBar`, `TextInput`, `Tabs`, `Panel`, `Card`, `ScrollArea`.

## Dependencies

| Package | Version | Pure | Reused for |
| :--- | :--- | :--- | :--- |
| `lin-community/draw2d` | `>=0.2.0` | yes | SDF anti-aliased rounded rects & lines (`*AA`), 5x7 font glyph table/lookup, RGBA pack/unpack and Porter-Duff alpha blend, Netpbm P3/P6 PPM exporters |

`gui` keeps its own public API, theme/layout semantics, `DrawList` command stream, and floating-point `SoftwareSurface` rasterizer; shared helpers are wrapped transparently.

## Installation

```toml
[dependencies]
"lin-community/gui" = ">=0.2.0"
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
	let ppm = surface.ToPpmP6()
	Println("Rendered commands: ${drawList.Len()}, PPM bytes: ${ppm.Len()}")
	0
}
```

## Benchmarks

`src/gui_test.lin` includes deterministic `@Bench` cases comparing cached vs uncached layout replay and full frame build (fixed 320x240 viewport and widget scene; cached cases warm the layout cache once, uncached cases call `InvalidateLayout`/`InvalidateCache` before every iteration), plus software rasterization.

```bash
lin bench . --samples 5 --format table
```

Measured baseline (`lin 0.20.2`, `aarch64-macos`, `--samples 5 --time 200ms`; medians vary by host):

| Benchmark | Median | B/op | allocs/op |
| :--- | ---: | ---: | ---: |
| `BenchGuiLayoutReplayCached` | 26.6 us | 0 B | 0 |
| `BenchGuiLayoutReplayUncached` | 34.2 us | 489 B | 10 |
| `BenchGuiFrameBuild` | 62.2 us | 8.2 KB | 43 |
| `BenchGuiFrameBuildUncached` | 59.2 us | 8.3 KB | 45 |
| `BenchGuiSoftwareRaster` | 4.6 ms | 0 B | 0 |

## License

Apache-2.0
