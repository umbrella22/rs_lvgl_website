---
title: UI 0.13 migration
description: Upgrade native features, startup, callbacks and reusable styles from rs_lvgl 0.9 to 0.13.
---

# UI 0.13 migration

Version 0.13.0 combines the 0.10–0.13 changes. Upgrade every direct rs_lvgl dependency together. Run `cargo tree -i rs_lvgl_sys` to check that the application and its adapters link one LVGL provider. See [Getting started](./getting-started.mdx) for installation.

## Configuration and initialization

- Remove `minimal-config`. For a small build, disable defaults on all direct dependencies and enable individual widgets and fonts. Select `widgets-vendored` and `fonts-vendored` independently for the bundled presets. A custom `LVGL_CONFIG_PATH` header must provide the requested capabilities.
- Remove `unsafe_no_autoinit` and `no-autoinit`. Once the clock and heap are ready, call `rs_lvgl::init()` on the UI thread before registering a display or creating styles or widgets. The application chooses its global allocator.
- Remove `drivers`, `custom_timer`, `custom_allocator`, `use-vendored-config` and the sys crate’s `rust_timer`. Use `rs_lvgl/rust_timer` for a Rust clock.
- The wrapper generator reads linked target metadata only. Remove calls to `rs_lvgl_sys::_bindgen_raw_src()`. When the build reports skipped methods, check `OUT_DIR/omitted-methods.txt` for signatures and reasons.

## Imperative API

`Obj::new()` uses the active screen directly. Each `on_event(move |event| ...)` listener receives only the event and must own its captures or borrow static data. Use `set_text` for temporary strings. `set_text_static` requires `&'static CStr`.

Remove `?` from `timer::update_clock` calls because the function returns unit. Handle errors from synthetic events and animation startup. Unmount the UI and finish flushes, DMA and callbacks before deleting the native display or deinitializing LVGL.

## Declarative UI

Clone a reusable `Style` before its first move. Extended properties use copy-on-write storage. Replace `Handlers` and `ValueChangedHandler` with the appropriate `on_*` builders and replace `Panel::action` with `Panel::header_action`.

### Mix typed controls in a row

A single `.child(...)` accepts a typed node directly. The range slider and textarea below share one array, so each uses `.into_view()`. The chart has a stable series ID.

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

### Pass custom widget properties

The gauge checks its value before mounting. A property update changes the existing arc in place. The native pointer is valid only within the corresponding UI lifetime.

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

## Verify the upgrade

Compile each `view` separately with native Rust. Run the feature checks in the [development guide](./development.md). On device, check callback cleanup, allocator pairing and display teardown order. See the [library migration guide](https://github.com/umbrella22/rs_lvgl/blob/v0.13.0/docs/ui-api-migration.md) for the complete changes.
