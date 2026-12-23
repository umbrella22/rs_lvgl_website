---
title: UI 0.17 迁移
description: 从 rs_lvgl 0.13 升级到 0.17，选择事件循环，混用不同类型的控件，并限制可视区域内的行数。
---

# UI 0.17 迁移

本文覆盖 0.14 至 0.17 的累计变更。使用 Rust 1.88 或更高版本，先按[快速开始](./getting-started.mdx)准备工具链，再一起升级直接依赖的 rs_lvgl 系列 crate。

```toml
[dependencies]
rs_lvgl = { version = "0.17.0", default-features = false, features = ["alloc"] }
rs_lvgl_ui = { version = "0.17.0", default-features = false, features = ["alloc", "components"] }
```

用 `cargo tree -e features -i rs_lvgl_sys` 确认只有一份原生实现，并按应用需要开启字体和控件。直接依赖 `rs_lvgl_sys` 的适配器也要支持 0.17。若适配器限定了 0.13，仅加 Cargo 补丁无法跨过版本约束。[独立 EmbedScope 示例](https://github.com/umbrella22/rs_lvgl/blob/main/examples/embedscope/README.md)使用 rs_lvgl 0.17.0 和 EmbedScope 0.7.0，通过自定义 `TreeSource` 提供控件名称。需要自动遍历原生对象时，请使用 `escope-lvgl` 0.7 并开启 `native`，与应用共用一份 `rs_lvgl_sys` 0.17.x。

## 选择一个事件循环

已有平台循环可以继续用 `rs_lvgl::init()`、单一时钟源和 `timer_handler()`。在时钟和内存就绪后，从 UI 线程初始化 LVGL。启动前调用 `Group::default`、原生 `Style::default`、`tick_inc` 或 `timer::update_clock` 会触发 panic。重新启动或接管宿主时会清空不足一毫秒的累计时间。

需要独占调度时，先停止其他调度循环。在同一线程串行执行原生调用和析构。尚未启动的实例使用不安全函数 `Lvgl::init()`，已由宿主初始化的实例使用 `Lvgl::attach()`。控制器不能跨线程移动。保留控制器，每轮调用一次 `step`，然后处理 UI 消息。平台已提供时钟时传入零时长。

```rust
use core::time::Duration;
use rs_lvgl::{Lvgl, RuntimeError};

pub fn pump<const OWNED: bool>(
    controller: &mut Lvgl<OWNED>,
    elapsed: Duration,
) -> Result<u32, RuntimeError> {
    controller.step(elapsed)
}
```

重复申请控制器返回 `Busy`。启动已运行但尚未被接管的实例返回 `AlreadyInitialized`，接管未启动的实例返回 `Uninitialized`。递归调度在消耗时间之前返回 `Reentrant`。可用 `try_timer_handler()` 获取调度错误。旧的自由函数和 UI 的 `timer_handler()` 在递归时返回零，未启动或已被接管时返回 `NO_TIMER_READY`。使用 `Screens::timer_handler` 的应用应保留原有平台循环，以便回收退出的页面。

丢弃控制器只会释放调度权。丢弃显示句柄也会保留原生状态。先卸载 UI、等待回调、刷新、DMA 和 GPU 操作结束，释放相关资源并停用所有别名，才能删除显示或关闭实例。只有拥有实例的控制器提供 `unsafe { controller.shutdown() }`。接管的实例交由宿主关闭，平台调用 `deinit` 前必须释放控制器。参见[完整显示示例](https://github.com/umbrella22/rs_lvgl/blob/v0.17.0/rs_lvgl/examples/byte_display.rs)。

## 更新错误匹配和类型化子节点

删除 `rs_lvgl_ui/nightly`。稳定版 Rust 现已为 `LvError`、`DisplayError`、`DisplayConfigError`、`PeriodError` 和 `UiError` 实现 `core::error::Error`。匹配这些非穷尽枚举时需要增加兜底分支。原生字体相关的 nightly 功能不变。

`views!` 先对每个控件做类型检查，再把结果放入同一个数组。每个表达式只求值一次。原有的 `.into_view()` 仍可使用。

```rust
use rs_lvgl_ui::prelude::*;

pub fn actions() -> View<()> {
    column(views![typed::label("Account"), typed::button("Save"), label("Ready")])
}
```

## 限制长列表的行数

固定行高继续使用 `.item_height(n)`。开启 `components` 后，可在行高变化时用 `RowHeights::new(&heights)?` 建立索引，再传给 `.row_heights(&index)`。每条记录需要一个正数像素高度，排序后同步更新索引。

窗口会计算部分可见行和额外预留行。`.max_rows(n)` 在构建行或更新文字缓存之前检查行数，超出时返回 `UiError::RowBudgetExceeded { required, limit }`。调整窗口或行数预算后重试。该限制只计算行数。

请使用 `virtual_text_list`，避免直接构造 `WidgetKind::SharedLabel`。短 UTF-8 文本现在内联存储。数据、顺序或格式变化时仍需更新缓存修订号。参见[窗口复用](https://github.com/umbrella22/rs_lvgl/blob/v0.17.0/docs/ui-composition.md#reusing-formatted-lines)。

## 更新代码生成工具

`CodeGen::generate()` 返回 `Generation`。把元组解构换成读取 `.tokens`、`.omissions` 和 `.inventory`。`Rusty`、`WrapperError`、`WrapperResult`、`LvWidget`、`LvFunc`、`LvArg` 和 `LvType` 已转为内部类型。

用 `OUT_DIR/widget-api.txt` 核对控件签名和封装状态，查看 `OUT_DIR/omitted-methods.txt` 了解跳过的原因。完整函数清单仍需查看目标平台的 bindgen 输出。运行 `python3 scripts/check-widget-api.py` 对比默认和核心配置，审阅差异后再用 `--write` 更新清单。

## 在同一行放置不同类型的控件

区间滑块和文本框的节点类型不同。分别配置控件属性后，用 `views!` 把它们放入同一行。图表的数据系列使用稳定的 ID。

```rust
// rs_lvgl_ui 0.17.0. Validate with check-development-ui against the pinned source.
use core::num::NonZeroU32;
use rs_lvgl_ui::prelude::*;

fn view(theme: &Theme) -> View<()> {
    column([
        label("Sensor controls").font(theme.title_font),
        row(views![
            typed::range_slider(0, 100,
                binding(SliderRange::new(20, 70), |_: SliderRange| ()))
                .width(px(220)).height(px(18)),
            typed::textarea(binding("42", |_: &str| ()))
                .accepted_chars("0123456789")
                .input_max_length(NonZeroU32::new(4))
                .cursor_position(Some(2)).cursor_click_position(false)
                .width(px(160)).height(px(52)),
        ]).flex_wrap(true).flex_reverse(false)
            .align_items(ItemAlign::Center).gap(24).padding(16),
        chart(ChartSpec::new(
            ChartType::Line,
            ChartAxes::new(ChartRange::new(0, 100), ChartRange::new(0, 100)),
            vec![ChartSeries::new(
                7, theme.accent, ChartData::values([20, 45, 30, 70]),
            )],
        )).width(px(420)).height(px(140)).key(Key::Named("readings")),
    ]).width(percent(100)).height(percent(100)).padding(24).gap(16)
        .background(theme.background).text_color(theme.text)
}
```

## 原地更新自定义控件

仪表会校验数值并更新已有的弧形控件。只在控件挂载期间使用原生指针。请把这个示例和上一个示例分开编译。

```rust
// rs_lvgl_ui 0.17.0 custom properties; native Rust compilation is required.
use core::ptr::NonNull;
use rs_lvgl::{sys, NativeObject};
use rs_lvgl_ui::prelude::*;

struct Gauge;
struct GaugeProps(i32);

impl CustomWidget for Gauge {
    type Props = GaugeProps;

    fn validate(props: &GaugeProps) -> Result<(), UiError> {
        if (0..=100).contains(&props.0) { Ok(()) }
        else { Err(UiError::InvalidProperty) }
    }

    fn create(&mut self, parent: &mut Obj<'_>, _: &GaugeProps)
        -> Result<CustomObject, UiError>
    {
        // SAFETY: this hook creates one live direct child for the mounted owner.
        unsafe {
            let child = NonNull::new(sys::lv_arc_create(parent.raw().as_ptr()))
                .ok_or(UiError::Allocation)?;
            CustomObject::new(parent, child)
        }
    }

    fn apply_props(&mut self, object: &mut CustomObject, props: &GaugeProps)
        -> Result<(), UiError>
    {
        // SAFETY: this hook exclusively borrows its live arc on the UI thread.
        unsafe { sys::lv_arc_set_value(object.raw().as_ptr(), props.0); }
        Ok(())
    }

    fn delete(&mut self, _: &mut CustomObject) {
        // No external registrations or retained buffers to retire in this widget.
    }
}

fn view(theme: &Theme) -> View<()> {
    column([custom(Gauge, GaugeProps(65)).key(Key::Named("gauge"))])
        .padding(24).width(percent(100)).height(percent(100))
        .background(theme.background).text_color(theme.text)
}
```
