# gui

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin、渲染器无关的即时模式跨平台 GUI 库。

100% `[pure]` —— 零 FFI、零 GPU 依赖。唯一依赖为纯 Lin 的 `lin-community/draw2d`（`>=0.2.0`），复用其 SDF 抗锯齿图元（`FillRoundedRectAA` / `DrawLineAA`）、共享 5x7 位图字模表、RGBA 色彩打包与 Porter-Duff Alpha 混合以及 Netpbm PPM 导出器。在 native、`wasm32-wasi` 与 `js` 目标上行为一致；既可将录制的 `DrawList` 转发至 OpenGL、Vulkan、SDL3、Raylib 或 HTML5 Canvas2D，也可通过内置 `SoftwareSurface` 直接光栅化为 RGBA 像素。

[English](README.md) | 中文

## 功能特性

- **几何与主题（`src/geometry.lin`、`src/theme.lin`）**：
  - `Vec2`、`Rect`（`Intersect`、`Inset`、`Expand`、`Translate`、`Contains`）、`EdgeInsets`。
  - `Color`（RGBA8、`0xRRGGBBAA` 打包、Porter-Duff 直通 Alpha 混合、`Lerp`、CSS `#RGB`/`#RGBA`/`#RRGGBB`/`#RRGGBBAA` 解析）。
  - `Theme.Dark()` 与 `Theme.Light()` 预设，支持自定义强调色、间距、内边距、圆角半径与字号缩放，以及无分配 `ThemeRole` 查询。
- **嵌套布局与脏缓存引擎（`src/layout_core.lin`、`src/layout_containers.lin`、`src/layout_cache.lin`）**：
  - `LayoutDir`（`Vertical`、`Horizontal`）、`Align`（`Start`、`Center`、`End`、`Stretch`）、`SizeSpec`（`Fixed`、`Flex`、`Auto`）。
  - `SolveFlexSizes` 一维求解器与嵌套 `LayoutStack`，支持 `VStack`、`HStack`、`Padding`、`Spacer`、`Grid`、`FlexHStack`、`FlexVStack` 与带裁剪的 `Scroll` 视口。
  - 脏布局重放缓存：未变化帧直接重放缓存的布局操作与状态增量；视口尺寸、主题布局度量或测量文本变化时自动失效。
- **渲染器无关 `DrawList` 与抗锯齿软件光栅化器（`src/draw_list.lin`、`src/software_surface.lin`）**：
  - `DrawCmd`（`FillRect`、`StrokeRect`、`FillRoundedRect`、`Line`、`Text`、`PushClip`、`PopClip`）保持完全兼容；`Commands()` 返回独立快照，`Clone()` 深拷贝命令流。
  - 默认委托 `draw2d@0.2.0` 的 `FillRoundedRectAA` 与 `DrawLineAA` 实现 SDF 抗锯齿圆角矩形与线段；可通过 `RenderOptions` 的 `useAntiAliasing: false` 切换回旧版像素精确光栅化。
  - HiDPI `dpiScale` 支持（默认 `1.0`，支持 `1.25` / `1.5` / `2.0` / `3.0` 等比例，自动缩放矩形、圆角、线宽、裁剪区与文字缩放系数）。
  - `RenderWithGlyphBlitter` 外部字形光栅化钩子：可接入 `lin-community/font` 等矢量/中文字体渲染器；回调返回 `false` 时自动回退到内置 5x7 ASCII 位图字体。
  - Netpbm PPM（`P3` / `P6`）导出与全量 `// SAFETY:` 注解。
- **即时模式上下文与完整控件集（`src/context.lin`、`src/widgets.lin`、`src/widgets_containers.lin`）**：
  - `GuiInput`（指针、按下/抬起边沿、滚轮、键盘事件、文本输入）与 `UiContext`（`BeginFrame`/`EndFrame`、FNV-1a 作用域 ID、`Tab`/`Shift+Tab` 焦点循环）。
  - 控件：`Label`、`MutedLabel`、`Heading`、`Separator`、`Button`、`PrimaryButton`、`Checkbox`、`RadioButton`、`Slider`、`ProgressBar`、`TextInput`、`Tabs`、`Panel`、`Card`、`ScrollArea`。

## 依赖

| 包 | 版本 | 纯 Lin | 复用能力 |
| :--- | :--- | :--- | :--- |
| `lin-community/draw2d` | `>=0.2.0` | 是 | SDF 抗锯齿圆角矩形与线段（`*AA`）、5x7 位图字模表、RGBA 打包与 Porter-Duff Alpha 混合、Netpbm P3/P6 导出 |

## 安装

```toml
[dependencies]
"lin-community/gui" = ">=0.2.0"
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
	let ppm = surface.ToPpmP6()
	Println("Rendered commands: ${drawList.Len()}, PPM bytes: ${ppm.Len()}")
	0
}
```

## 基准测试

```bash
lin bench . --samples 5 --format table
```

## 许可证

Apache-2.0
