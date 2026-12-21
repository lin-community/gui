# gui

Pure-Lin, renderer-agnostic immediate-mode cross-platform GUI library for the [Lin](https://github.com/linlang-dev/lin) programming language.

100% `[pure]` — zero FFI and zero GPU requirements. The only dependency is the pure-Lin `lin-community/draw2d` package, which provides the shared 5x7 bitmap font, RGBA color/alpha-blend helpers, and Netpbm PPM exporters. Works identically across native, `wasm32-wasi`, and `js` targets. Forward recorded `DrawList` commands to OpenGL, Vulkan, SDL3, Raylib, or HTML5 Canvas2D, or rasterize directly into RGBA pixels using the built-in `SoftwareSurface`.

## Features

- **Geometry & Theme (`src/theme.lin`)**:
  - `Vec2`, `Rect` (`Intersect`, `Inset`, `Expand`, `Translate`, `Contains`), `EdgeInsets`.
  - `Color` (RGBA8, `0xRRGGBBAA` packing, Porter-Duff straight-alpha blending, `Lerp`, CSS `#RGB`/`#RGBA`/`#RRGGBB`/`#RRGGBBAA` hex parsing).
  - `Theme.Dark()` & `Theme.Light()` presets with customizable accent, spacing, padding, corner radius, and font scale.
- **Nested Layout Engine (`src/layout.lin`)**:
  - `LayoutDir` (`Vertical`, `Horizontal`), `Align` (`Start`, `Center`, `End`, `Stretch`), `SizeSpec` (`Fixed`, `Flex`, `Auto`).
  - `SolveFlexSizes` 1D solver and nested `LayoutStack` supporting `VStack`, `HStack`, `Padding`, `Spacer`, `Grid`, `FlexHStack`, `FlexVStack`, and clipped `Scroll` viewports.
  - Dirty layout cache: unchanged frames replay cached layout operations/deltas without cloning op structs or flex spec lists per hit, automatically invalidating on viewport/size, theme layout-metric, and measured text changes (`InvalidateCache`, `CacheHits`, `CacheMisses`, `CacheInvalidations`).
- **Renderer-Agnostic `DrawList` & Software Rasterizer (`src/draw.lin`)**:
  - `DrawCmd`: `FillRect`, `StrokeRect`, `FillRoundedRect`, `Line`, `Text`, `PushClip`, `PopClip`; `Commands()` returns a defensive snapshot and `Clone()` deep-copies a draw list.
  - Built-in crisp 5x7 printable ASCII bitmap font (`Font5x7Glyph`, `MeasureText`) sharing the `draw2d` glyph table.
  - Pure-Lin RGBA8888 `SoftwareSurface` with scissor clip stack, alpha blending, and Netpbm PPM (`P3` / `P6`) export through `draw2d` exporters.
- **Immediate-Mode Context & Full Widget Suite (`src/context.lin`, `src/widgets.lin`)**:
  - `GuiInput` (pointer, press/release transitions, scroll wheel, keyboard events, text input).
  - `UiContext` (`BeginFrame`/`EndFrame`, FNV-1a scoped widget IDs, hover/active/focus tracking, `Tab`/`Shift+Tab` focus cycling).
  - Widgets: `Label`, `MutedLabel`, `Heading`, `Separator`, `Button`, `PrimaryButton`, `Checkbox`, `RadioButton`, `Slider`, `ProgressBar`, `TextInput`, `Tabs`, `Panel`, `Card`, `ScrollArea`.

## Dependencies

| Package | Version | Pure | Reused for |
| :--- | :--- | :--- | :--- |
| `lin-community/draw2d` | `0.1.3` | yes | 5x7 font glyph table/lookup, RGBA pack/unpack and Porter-Duff alpha blend, Netpbm P3/P6 PPM exporters |

`gui` keeps its own public API, theme/layout semantics, `DrawList` command stream, and floating-point `SoftwareSurface` rasterizer; shared helpers are wrapped transparently so all existing signatures and pixel output are preserved.

## Installation

```toml
[dependencies]
"lin-community/gui" = "0.1.1"
```

```bash
lin fetch
```

## Quick Start

```lin
import gui

pub fun Main() -> I64 {
	let ui = gui.UiContext.WithTheme(360.0, 240.0, gui.Theme.Dark())
	var darkMode = true
	var volume = 0.65
	var query = "Lin"
	var activeTab = 0
	let tabs: List[String] = ["Overview", "Settings"]

	ui.BeginFrame(gui.GuiInput.New())
	ui.BeginPadding(gui.EdgeInsets.All(10.0))
	_ = ui.Panel("Control Center", 220.0, () => {
		_ = ui.Heading("Pure-Lin GUI")
		activeTab = ui.Tabs("main", tabs, activeTab)
		darkMode = ui.Checkbox("Dark Mode", darkMode)
		volume = ui.Slider("Volume", volume, 0.0, 1.0)
		_ = ui.ProgressBar(volume)
		query = ui.TextInput("search", query, "Type here...")
		if ui.PrimaryButton("Apply") {
			Println("Applied!")
		}
	})
	_ = ui.EndLayout()
	let drawList = ui.EndFrame()

	// Render directly with the built-in software rasterizer (or forward drawList to GPU/Canvas2D)
	var surface = gui.SoftwareSurface.NewFilled(360, 240, ui.Theme().background)
	surface.Render(drawList)
	let ppm = surface.ToPpmP3()
	Println("Rendered commands: " + I64ToString(drawList.Len()) + ", PPM bytes: " + I64ToString(ppm.Len()))
	0
}
```

## Benchmarks

`src/gui_test.lin` includes deterministic `@Bench` cases comparing cached vs uncached layout replay and full frame build (fixed 320x240 viewport and widget scene; cached cases warm the layout cache once, uncached cases call `InvalidateLayout`/`InvalidateCache` before every iteration), plus software rasterization.

```bash
lin bench . --samples 5 --format table
```

Measured baseline (`lin 0.20.0-dev`, `aarch64-macos`, `--samples 7 --time 250ms`; medians vary by host):

| Benchmark | Median | B/op | allocs/op |
| :--- | ---: | ---: | ---: |
| `BenchGuiLayoutReplayCached` | 31.8 us | 0 B | 0 |
| `BenchGuiLayoutReplayUncached` | 52.2 us | 477 B | 10 |
| `BenchGuiFrameBuild` | 87.4 us | 8.2 KB | 43 |
| `BenchGuiFrameBuildUncached` | 84.6 us | 8.3 KB | 45 |
| `BenchGuiSoftwareRaster` | 7.9 ms | 0 B | 0 |

## License

Apache-2.0
