---
title: UI 0.13 migration
description: Migrate the cumulative rs_lvgl UI changes from 0.9 to 0.13.
---

# UI 0.13 migration

This guide covers the cumulative 0.10–0.13 changes. Use one 0.13.0 checkout for all four crates until publication.

## Native initialization and features

Call rs_lvgl::init() after the clock and heap are ready and before any LVGL operation. Remove unsafe_no_autoinit and no-autoinit. The old drivers, custom_timer, use-vendored-config and custom_allocator switches are gone. Native configuration uses additive widgets-vendored, fonts-vendored, widget-* and font-* features. An application LVGL_CONFIG_PATH is authoritative and validated against requested capabilities.

The wrapper generator consumes linked target metadata. Do not call rs_lvgl_sys::_bindgen_raw_src() or scan a host target directory. Inspect OUT_DIR/omitted-methods.txt when the build reports unsupported signatures.

## Imperative API

Obj::new uses the active screen without extending a local reference lifetime. on_event(move |event| ...) owns each callback capture and receives only the event. Retained pointers and static strings require their documented unsafe or 'static contracts.

timer::update_clock returns unit. Synthetic event helpers and animation start return checked results. Complete flushes, DMA and callbacks before display deletion or deinitialization.

## Declarative UI

Style is cloneable and no longer Copy. Extended properties use copy-on-write storage. Passive nodes allocate handler storage only when a handler is added. Use ordinary constructors for heterogeneous children and typed constructors for compile-time modifiers. Call .into_view() when mixing typed nodes in an array. Replace Handlers, ValueChangedHandler and Panel::action with current on_* builders and Panel::header_action.

## Verification

Run the workspace tests and feature-specific checks in the development guide. On a device, verify allocator pairing, callback teardown and display deletion after all rendering work completes.
