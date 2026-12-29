# gui

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin、渲染器无关的即时模式跨平台 GUI 库。

100% `[pure]` —— 零 FFI、零 GPU 依赖。唯一依赖为纯 Lin 的 `lin-community/draw2d`（`>=0.2.2`），复用其 SIMD `ClearAll`/`FillRect`/`BlendRect`、SDF 抗锯齿图元（`FillRoundedRectAA` / `DrawLineAA`）、共享 5x7 位图字模表、RGBA 色彩打包与 Porter-Duff Alpha 混合以及 Netpbm PPM 导出器。在 native、`wasm32-wasi` 与 `js` 目标上行为一致；既可将录制的 `DrawList` 转发至 OpenGL、Vulkan、SDL3、Raylib 或 HTML5 Canvas2D，也可通过内置 `SoftwareSurface` 直接光栅化为 RGBA 像素。

[English](README.md) | 简体中文

## 功能特性

- **几何与主题（`src/geometry.lin`、`src/theme.lin`）**：
  - `Vec2`、`Rect`（`Intersect`、`Inset`、`Expand`、`Translate`、`Contains`）、`EdgeInsets`。
  - `Color`（RGBA8、`0xRRGGBBAA` 打包、Porter-Duff 直通 Alpha 混合、`Lerp`、CSS `#RGB`/`#RGBA`/`#RRGGBB`/`#RRGGBBAA` 解析）。
  - `Theme.Dark()` 与 `Theme.Light()` 预设，支持自定义强调色、间距、内边距、圆角半径与字号缩放，以及无分配 `ThemeRole` 查询。
- **嵌套布局与脏缓存引擎（`src/layout_core.lin`、`src/layout_containers.lin`、`src/layout_cache.lin`）**：
  - `LayoutDir`（`Vertical`、`Horizontal`）、`Align`（`Start`、`Center`、`End`、`Stretch`）、`SizeSpec`（`Fixed`、`Flex`、`Auto`）。
  - `SolveFlexSizes` 一维求解器与嵌套 `LayoutStack`，支持 `VStack`、`HStack`、`Padding`、`Spacer`、`Grid`、`FlexHStack`、`FlexVStack` 与带裁剪的 `Scroll` 视口。
  - 脏布局重放缓存：未变化帧直接重放缓存的布局操作与状态增量；视口尺寸、主题布局度量或测量文本变化时自动失效。
- **渲染器无关 `DrawList` 与抗锯齿软件光栅化器（`src/draw_list.lin`、`src/dirty_rect.lin`、`src/software_surface.lin`、`src/software_render.lin`、`src/software_primitives.lin`）**：
  - `DrawCmd`（`FillRect`、`StrokeRect`、`FillRoundedRect`、`Line`、`Text`、`PushClip`、`PopClip`）保持完全兼容；`Commands()` 返回独立快照，`Clone()` 深拷贝命令流。
  - `NewWithOptions` / `Resize` 采用 `WithCapacity` + `SetLen` + `draw2d@0.2.2` SIMD `ClearAll` 一次性初始化，`Clone` 使用 `AppendSlice` 深拷贝；`Clear` / `FillRect` 直接委托 `draw2d` SIMD `ClearAll` / `FillRect` / SWAR `BlendRect`；`RenderWithOptions`、`RenderDirty` 与 `RenderWithGlyphBlitter` 在外层复用单次 `fixed` `SurfaceRgba` 视图。
  - 增量脏矩形 API：`MarkDirty(rect)`（按 `dpiScale` 缩放逻辑坐标并合并，超过整屏 70% 自动升级全屏）、`DirtyRect()`（返回物理像素包围盒）、`ClearDirty()` 与 `RenderDirty(drawList, bg, dirtyRect) -> I64`（过滤 `NaN`/`Inf`、按命令包围盒剔除并严格守卫裁剪栈平衡）。
  - 默认委托 `draw2d@0.2.2` 的 `FillRoundedRectAA` 与 `DrawLineAA` 实现 SDF 抗锯齿圆角矩形与线段；可通过 `RenderOptions` 的 `useAntiAliasing: false` 切换回旧版像素精确光栅化。
  - HiDPI `dpiScale` 支持（默认 `1.0`，支持 `1.25` / `1.5` / `2.0` / `3.0` 等比例，自动缩放矩形、圆角、线宽、裁剪区与文字缩放系数）。
  - `RenderWithGlyphBlitter` 外部字形光栅化钩子：可接入 `lin-community/font` 等矢量/中文字体渲染器；回调返回 `false` 时自动回退到内置 5x7 ASCII 位图字体。
  - Netpbm PPM（`P3` / `P6`）导出与全量 `// SAFETY:` 注解。
- **即时模式上下文与完整控件集（`src/context.lin`、`src/widgets.lin`、`src/widgets_containers.lin`）**：
  - `GuiInput`（指针、按下/抬起边沿、滚轮、键盘事件、文本输入）与 `UiContext`（`BeginFrame`/`EndFrame`、FNV-1a 作用域 ID、`Tab`/`Shift+Tab` 焦点循环）。
  - 控件：`Label`、`MutedLabel`、`Heading`、`Separator`、`Button`、`PrimaryButton`、`Checkbox`、`RadioButton`、`Slider`、`ProgressBar`、`TextInput`、`Tabs`、`Panel`、`Card`、`ScrollArea`。
- **GPU 后端三角化 DIP 抽象（`src/gpu_backend.lin`）**：
  - 定义 `GpuRenderBackend` trait、`GpuVertex`、`GpuDrawBatch`、`GpuDrawData` 与有界 `TessellateDrawList(list, viewportW, viewportH)`（`MAX_GPU_VERTICES = 65536`、`MAX_GPU_INDICES = 262144`、`MAX_GPU_BATCHES = 1024`、`MAX_CORNER_SEGMENTS = 8`），并提供 `MockGpuRenderBackend`。
- **平台宿主与无障碍树（`src/platform_a11y.lin`）**：
  - `WindowHost`（`MockWindowHost` 窗口尺寸/DPI/焦点/关闭状态）、`ClipboardHost`（`MockClipboardHost`，`MAX_CLIPBOARD_BYTES = 1048576`）、UTF-8 安全 `ImeInputState`（`MAX_IME_PREEDIT_BYTES = 1024`、`Start`/`SetPreedit`/`MoveCaretLeft`/`MoveCaretRight`/`Commit`/`Cancel`/`ComposeText`）与 `AccessibilityTree`（`A11yRole`、`A11yNode`，`MAX_A11Y_NODES = 4096`，支持 `SetFocus`/`FocusNext`/`FocusPrev` 与命中测试）。

## 依赖

| 包 | 版本 | 纯 Lin | 复用能力 |
| :--- | :--- | :--- | :--- |
| `lin-community/draw2d` | `>=0.2.2` | 是 | SIMD `ClearAll`/`FillRect`/SWAR `BlendRect`、SDF 抗锯齿圆角矩形与线段（`*AA`）、5x7 位图字模表、RGBA 打包与 Porter-Duff Alpha 混合、Netpbm P3/P6 导出 |

## 安装

需要 Lin `>= 0.22.0`。

```toml
[dependencies]
"lin-community/gui" = "0.2.2"
```

```bash
lin fetch
```

## 快速开始

完整 HiDPI 掌机 HUD 示例见 [examples/pocket_hud.lin](examples/pocket_hud.lin)。

```lin
import draw2d
import gui

pub fun Main() -> I64 {
	let theme = gui.Theme.Dark().WithCornerRadius(8.0)
	let ui = gui.UiContext.WithTheme(320.0, 200.0, theme)
	var volume = 0.65

	ui.BeginFrame(gui.GuiInput.New())
	ui.FillBackground()
	ui.BeginPadding(gui.EdgeInsets.All(10.0))
	ui.BeginPanel("Control Center", 180.0)
	volume = ui.Slider("Volume", volume, 0.0, 1.0)
	_ = ui.ProgressBar(volume)
	if ui.PrimaryButton("Apply") {
		Println("Applied!")
	}
	_ = ui.EndPanel()
	_ = ui.EndLayout()
	let drawList = ui.EndFrame()

	var surface = gui.SoftwareSurface.NewWithOptions(640, 400, theme.background, gui.RenderOptions.WithDpiScale(2.0))
	surface.RenderWithGlyphBlitter(drawList, (var dst: draw2d.SurfaceRgba, x: I64, y: I64, text: String, color: U32, scale: I64) => {
		_ = dst
		_ = x
		_ = y
		_ = text
		_ = color
		_ = scale
		false // 回退至内置 5x7 字体；可在此接入 lin-community/font
	})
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

`src/gui_bench_test.lin` 新增 4 项 800×600 `@Bench`（表面分配初始化、SIMD 清屏、约 120 条命令全量仪表盘渲染与 `120x40` 状态条脏矩形局部重绘）；`src/gui_test.lin` 保留既有 320×240 基准。

```bash
lin bench . --samples 5 --time 200ms
```

空闲串行实测基线（`lin 0.21.3`，`aarch64-macos`，`samples=5`，`warmup=50ms`，`time=200ms`）：

| Benchmark | 优化前（`0.2.0`） | 优化后（`0.2.1`） | 吞吐量 / 说明 | B/op | allocs/op |
| :--- | ---: | ---: | :--- | ---: | ---: |
| `BenchGuiSurfaceNew800x600` | — | 119.1 us | 15.02 GB/s | 1.8 MB | 3 |
| `BenchGuiClear800x600` | — | 31.9 us | 56.10 GB/s | 0 B | 0 |
| `BenchGuiRenderFull800x600` | — | 932.6 us | 1.92 GB/s | 0 B | 0 |
| `BenchGuiRenderDirtyPatch800x600` | — | 29.7 us | 615.9 MB/s（较全量快 **31.4×**） | 0 B | 0 |
| `BenchGuiLayoutReplayCached` | 19.1 us | 17.4 us | — | 0 B | 0 |
| `BenchGuiLayoutReplayUncached` | 28.0 us | 24.8 us | — | 485 B | 10 |
| `BenchGuiFrameBuild` | 51.3 us | 46.9 us | — | 8.7 KB | 53 |
| `BenchGuiFrameBuildUncached` | 51.2 us | 46.4 us | — | 8.8 KB | 55 |
| `BenchGuiSoftwareRaster` | 327.5 us | 132.9 us | 2.15 GB/s（较 `0.2.0` 894.6 MB/s 快 **2.46×**） | 0 B | 0 |

## Known Limitations

- `dirtyRect` 当前仅维护单个合并包围盒（面积超过 70% 自动升级全屏）；若对角线两角落同时变脏会合并为较大包围盒。
- 使用 `RenderWithGlyphBlitter` 时，回调只能通过传入的 `var draw2d.SurfaceRgba` 绘制，不可在回调内别名访问所属 `SoftwareSurface`。
- 表面单边上限 `16384`、总像素上限 `67_108_864`，超限或非正尺寸安全返回 `0x0` 空表面。

## 许可证

Apache-2.0
