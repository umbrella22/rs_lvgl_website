---
title: UI 0.17 migration
description: Upgrade from rs_lvgl 0.13 to 0.17, choose a timer loop, mix typed widgets and budget virtual rows.
---

# UI 0.17 migration

See [Getting started](./getting-started.mdx) for toolchain setup.

This guide covers the cumulative 0.14–0.17 changes. Use Rust 1.88 or newer.
Upgrade all direct dependencies on the four crates together. Include any
adapters with a direct `rs_lvgl_sys` dependency. An adapter pinned to 0.13
needs a compatible release or a source update. A Cargo patch alone cannot
satisfy an incompatible version range.

```toml
[dependencies]
rs_lvgl = { version = "0.17.0", default-features = false, features = ["alloc"] }
rs_lvgl_ui = { version = "0.17.0", default-features = false, features = ["alloc", "components"] }
```

Inspect `cargo tree -e features -i rs_lvgl_sys`
for a single linked provider with the intended native capabilities. Existing
additive presets and explicit configuration headers are unchanged. The
[independent EmbedScope example](https://github.com/umbrella22/rs_lvgl/blob/main/examples/embedscope/README.md) pairs
rs_lvgl 0.17.0 with EmbedScope 0.7.0. It uses a custom `TreeSource` for named
controls. For native inspection, use `escope-lvgl` 0.7 with the `native`
feature and a single `rs_lvgl_sys` 0.17.x provider.

## Choose one event loop

Existing platform loops can keep `rs_lvgl::init()`, one clock source and
`timer_handler()`. Call init on the UI thread after preparing clocks and
memory. `Group::default`, native `Style::default`, `tick_inc` and
`timer::update_clock` panic if called before startup. Fractional ticks reset
on a new Rust lifecycle and on attachment to an existing host.

For exclusive dispatch, choose unsafe `Lvgl::init()` for a stopped instance
or unsafe `Lvgl::attach()` for one started by the host. Serialize all native
access and destructors on one thread. Stop competing pumps first. Neither
controller can move to another thread. Keep it alive and call `step` once
per iteration, then drain UI messages. Pass zero elapsed time if your
platform already supplies the clock.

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

A second claim returns `Busy`. Starting an already live, unclaimed instance
returns `AlreadyInitialized`. Attaching to a stopped instance returns
`Uninitialized`. Recursive dispatch returns `Reentrant` before consuming
elapsed time. The free `try_timer_handler()` exposes these dispatch errors.
The free and UI `timer_handler()` return zero on recursive dispatch and
`NO_TIMER_READY` when stopped or claimed. Keep the platform loop for
`Screens::timer_handler`, which also collects retiring pages.

Dropping a controller only releases its claim. Dropping a display handle
leaves native state alive. Unmount UI trees, finish callbacks and outstanding
flushes, DMA and GPU work, release resources and retire all aliases before
unsafe deletion or shutdown. Only the owning controller exposes
`unsafe { controller.shutdown() }`. An attached host owns teardown. Release
any claim before calling platform `deinit`. See the
[complete display example](https://github.com/umbrella22/rs_lvgl/blob/v0.17.0/rs_lvgl/examples/byte_display.rs).

## Update error matches and typed children

Remove `rs_lvgl_ui/nightly`. Stable Rust now provides `core::error::Error`
for `LvError`, `DisplayError`, `DisplayConfigError`, `PeriodError` and
`UiError`. Add a fallback arm in downstream matches on these non-exhaustive
enums. The separate native nightly font feature is unchanged.

Use `views!` to erase mixed children after widget-specific checks. It
evaluates each expression once and returns an array. Individual
`.into_view()` calls still work.

```rust
use rs_lvgl_ui::prelude::*;

pub fn actions() -> View<()> {
    column(views![typed::label("Account"), typed::button("Save"), label("Ready")])
}
```

## Budget long lists

Fixed-height lists can keep `.item_height(n)`. With `components`, build a
`RowHeights::new(&heights)?` index once per geometry change and pass it
to `.row_heights(&index)` for variable rows. Use one positive pixel height
per record. Reordering records requires a matching index. A window includes
partially visible rows and overscan. Set `.max_rows(n)` to reject a larger
window before calling the row builder or touching the text cache. Handle
`UiError::RowBudgetExceeded { required, limit }` by changing the geometry
or the budget. The limit counts rows only.

Use `virtual_text_list` instead of constructing `WidgetKind::SharedLabel`
directly. Its payload now holds short UTF-8 lines inline. Continue advancing
the cache revision when data, order or formatting changes. See
[window reuse](https://github.com/umbrella22/rs_lvgl/blob/v0.17.0/docs/ui-composition.md#reusing-formatted-lines).

## Update generator integrations

Replace tuple destructuring of `CodeGen::generate()` with field access on
`Generation` using `.tokens`, `.omissions` and `.inventory`. The internal
`Rusty`, `WrapperError`, `WrapperResult`, `LvWidget`, `LvFunc`, `LvArg`
and `LvType` are private. Replace `get_widgets`, `get_function_names` and
`load_func_defs` with the widget inventory for coverage checks. For a full
function list, inspect the linked target's bindgen output directly.

The build emits `OUT_DIR/widget-api.txt` and `OUT_DIR/omitted-methods.txt`.
The inventory records native widget signatures and either generated Rust
declarations, a handwritten marker or an omission reason. Handwritten Rust
signatures and non-widget APIs are outside this comparison. Run
`python3 scripts/check-widget-api.py` on the bundled configuration and review
the diff before regenerating baselines. Use
`python3 scripts/check-ui-api.py --locked` for consumer compile checks.

## Mix typed controls in a row

The range slider and text area have different node types. Group them with `views!` after setting their widget-specific properties. The chart keeps a stable series ID.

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

## Update a custom widget in place

The gauge validates each value and updates its existing arc. Keep the native pointer within the lifetime of the mounted widget. Compile this example separately from the previous one.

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
