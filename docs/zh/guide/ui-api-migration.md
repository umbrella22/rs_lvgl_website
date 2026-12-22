---
title: UI 0.13 迁移
description: 说明从 0.9 到 0.13 的累计 rs_lvgl UI 变更。
---

# UI 0.13 迁移

本指南覆盖 0.10–0.13 的累计变更。正式发布前，四个 crate 都使用同一份 0.13.0 源码。

## 原生初始化与特性

调用 rs_lvgl::init() after the clock and heap are ready and before any LVGL operation. Remove unsafe_no_autoinit and no-autoinit. The old drivers, custom_timer, use-vendored-config and custom_allocator switches are gone. Native configuration uses additive widgets-vendored, fonts-vendored, widget-* and font-* features. An application LVGL_CONFIG_PATH is authoritative and validated against requested capabilities.

The wrapper generator consumes linked target metadata. Do not call rs_lvgl_sys::_bindgen_raw_src() or scan a host target directory. Inspect OUT_DIR/omitted-methods.txt when the build reports unsupported signatures.

## 命令式 API

Obj::new uses the active screen without extending a local reference lifetime. on_event(move |event| ...) owns each callback capture and receives only the event. Retained pointers and static strings require their documented unsafe or 'static contracts.

timer::update_clock returns unit. Synthetic event helpers and animation start return checked results. Complete flushes, DMA and callbacks before display deletion or deinitialization.

## 声明式 UI

Style is cloneable and no longer Copy. Extended properties use copy-on-write storage. Passive nodes allocate handler storage only when a handler is added. Use ordinary constructors for heterogeneous children and typed constructors for compile-time modifiers. Call .into_view() when mixing typed nodes in an array. Replace Handlers, ValueChangedHandler and Panel::action with current on_* builders and Panel::header_action.

## 验证

运行工作区测试和开发指南中的特性检查。在设备上确认分配器配对、回调清理和所有渲染工作完成后的显示删除。
