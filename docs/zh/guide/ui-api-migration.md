---
title: UI 0.13 迁移
description: 从 0.9 升级到 0.13 时，如何选择原生能力、初始化 LVGL、管理回调和复用样式。
---

# UI 0.13 迁移

0.13.0 合并了 0.10 到 0.13 的变更。一起升级项目直接依赖的 `rs_lvgl` 系列 crate。运行 `cargo tree -i rs_lvgl_sys`，确认应用与所有适配器只链接一份 LVGL。安装命令见[快速开始](./getting-started.mdx)。

## 配置和初始化

- 删除 `minimal-config`。要精简固件，在所有直接依赖上关闭默认特性，再按需启用控件与字体。`widgets-vendored` 和 `fonts-vendored` 分别启用内置预设。自定义 `LVGL_CONFIG_PATH` 头文件必须满足请求的能力。
- 删除 `unsafe_no_autoinit` 和 `no-autoinit`。时钟和堆就绪后，在 UI 线程调用 `rs_lvgl::init()`，然后再注册显示、创建样式或控件。全局分配器由应用选择。
- 删除旧的 `drivers`、`custom_timer`、`custom_allocator`、`use-vendored-config` 和 sys 层的 `rust_timer`。需要 Rust 时钟时启用 `rs_lvgl/rust_timer`。
- 包装器生成器只读取目标依赖的构建元数据。删除对 `rs_lvgl_sys::_bindgen_raw_src()` 的调用。构建提示跳过方法时，在 `OUT_DIR/omitted-methods.txt` 查找具体签名和原因。

## 命令式 API

`Obj::new()` 直接使用活动屏幕。`on_event(move |event| ...)` 只接收事件，每次注册的闭包都要拥有捕获的数据，或引用静态数据。临时文本用 `set_text`，`set_text_static` 要求 `&'static CStr`。

`timer::update_clock` 返回单元值，移除调用处的 `?`。发送合成事件和启动动画时要处理返回的错误。先卸载 UI，等待刷新、DMA 和回调结束，再删除原生显示或反初始化。

## 声明式 UI

复用 `Style` 时，在第一次传值前调用 `clone()`。扩展属性采用写时复制。用 `on_*` 构造方法替换 `Handlers` 和 `ValueChangedHandler`，把 `Panel::action` 改成 `Panel::header_action`。

### 在同一行放置不同类型的控件

单个 `.child(...)` 可以直接接收类型化节点。下面的范围滑块和文本框放在同一个数组中，因此分别调用 `.into_view()`。图表使用稳定的序列 ID。

```rust
// rs_lvgl_ui 0.13.0; validate with check-development-ui against the pinned source.
use core::num::NonZeroU32;
use rs_lvgl_ui::prelude::*;

fn view(theme: &Theme) -> View<()> {
    column([
        label("Sensor controls").font(theme.title_font),
        row([
            typed::range_slider(0, 100,
                binding(SliderRange::new(20, 70), |_: SliderRange| ()))
                .width(px(220)).height(px(18)).into_view(),
            typed::textarea(binding("42", |_: &str| ()))
                .accepted_chars("0123456789")
                .input_max_length(NonZeroU32::new(4))
                .cursor_position(Some(2)).cursor_click_position(false)
                .width(px(160)).height(px(52)).into_view(),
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

### 传递自定义控件属性

仪表在挂载前检查取值范围。属性更新只修改已有圆弧的数值。原生指针仅在对应的 UI 生命周期内使用。

```rust
// rs_lvgl_ui 0.13.0 custom properties; native Rust compilation is required.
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

## 验证升级

以上两个 `view` 片段分别用原生 Rust 编译。按[开发指南](./development.md)检查特性组合，并在设备上验证回调清理、分配与释放配对和显示销毁顺序。完整变更见[库迁移指南](https://github.com/umbrella22/rs_lvgl/blob/v0.13.0/docs/ui-api-migration.md)。
