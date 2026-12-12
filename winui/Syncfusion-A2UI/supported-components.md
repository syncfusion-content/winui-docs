---
layout: post
title: Supported Syncfusion® A2UI Components for WinUI | Syncfusion®
description: Reference guide to all Syncfusion® A2UI for WinUI adapters, grouped by category with A2UI component IDs and brief descriptions.
control: A2UI Supported Components
platform: WinUI
documentation: ug
---

# Supported Syncfusion® A2UI Components for WinUI

The `Syncfusion.A2UI.WinUI` package includes **40 Syncfusion® WinUI control adapters** and **34 basic A2UI catalog primitives** in one A2UI v0.9 catalog.

An agent can send these components in `createSurface` or `updateComponents` messages. `A2uiSurface` renders them through the platform host. Use the exact adapter ID from this page in the payload's `component` property. Supported properties and events vary by adapter.

See [Getting Started](./getting-started) to register the catalog and render a surface. The Composer sample shows how to author and preview A2UI messages.

## Syncfusion® WinUI catalog

### Data and scheduling

| Component ID | Description |
| --- | --- |
| `SyncfusionDataGrid` | Data grid for tabular rows, sorting, filtering, grouping, editing, and selection. |
| `SyncfusionTreeGrid` | Hierarchical data grid with expandable parent-child rows. |
| `SyncfusionTreeView` | Hierarchical data with expansion, selection, check boxes, and actions. |
| `SyncfusionCalendar` | Calendar view for date display, navigation, and selection. |
| `SyncfusionScheduler` | Event scheduler with day, week, month, agenda, and timeline views. |
| `SyncfusionKanban` | Kanban workflow board with columns, cards, swimlanes, and drag-and-drop. |

### Charts

| Component ID | Description |
| --- | --- |
| `SyncfusionCartesianChart` | Cartesian chart with multiple series types, axes, legends, and tooltips. |
| `SyncfusionPieChart` | Pie and doughnut chart for proportional comparisons. |
| `SyncfusionFunnelChart` | Funnel chart displaying stages of a process with proportional widths. |
| `SyncfusionPolarChart` | Polar chart plotting values around a circular axis. |
| `SyncfusionPyramidChart` | Pyramid chart displaying proportional values as stacked segments. |
| `SyncfusionChart` | Configurable chart that renders a supported chart presentation based on the supplied type and data. |

### Layout, content, and AI

| Component ID | Description |
| --- | --- |
| `SyncfusionDockingManager` | Docking layout for docked, tabbed, floating, document, and auto-hidden panes. |
| `SyncfusionMarkdownViewer` | Markdown viewer that renders headings, lists, links, tables, code blocks, and other Markdown content as native WinUI elements. |
| `SyncfusionAIAssistView` | AI-assisted conversational interface for prompts, responses, suggestions, toolbars, and response actions. |

### Editors and inputs

| Component ID | Description |
| --- | --- |
| `SyncfusionComboBox` | Searchable drop-down selection input with bindable value and text. |
| `SyncfusionAutocomplete` | Type-ahead input with filtered suggestions and selection support. |
| `SyncfusionMaskedEntry` | Text input constrained by a mask pattern. |
| `SyncfusionNumericEntry` | Numeric input with formatting, range constraints, and spin buttons. |
| `SyncfusionDatePicker` | Date selection input. |
| `SyncfusionTimePicker` | Time selection input. |
| `SyncfusionColorPicker` | Color and gradient selection control. |
| `SyncfusionSegmented` | Segmented control for selecting an option from a compact set. |
| `SyncfusionSlider` | Slider for selecting a single numeric value. |
| `SyncfusionRangeSlider` | Slider for selecting minimum and maximum values. |
| `SyncfusionRating` | Symbol or star rating input with configurable precision and appearance. |

### Color palettes

| Component ID | Description |
| --- | --- |
| `SyncfusionColorPalette` | Palette-based color selection control. |
| `SyncfusionDropDownColorPalette` | Drop-down color selector with embedded palettes. |
| `SyncfusionDropDownColorPicker` | Drop-down color picker with an embedded spectrum editor. |

### Calendar pickers

| Component ID | Description |
| --- | --- |
| `SyncfusionCalendarDatePicker` | Calendar-based input for selecting a single date. |
| `SyncfusionCalendarDateRangePicker` | Calendar-based input for selecting a start and end date. |

### Gauges

| Component ID | Description |
| --- | --- |
| `SyncfusionLinearGauge` | Linear gauge for numeric ranges, scales, pointers, and indicators. |
| `SyncfusionRadialGauge` | Radial gauge with axes, pointers, ranges, and annotations. |

### Display and utility

| Component ID | Description |
| --- | --- |
| `SyncfusionShimmer` | Animated placeholder displayed while content is loading. |
| `SyncfusionBadgeView` | Badge displayed over or near another visual element. |
| `SyncfusionAvatarView` | Avatar using an image, initials, shape, or grouped items. |
| `SyncfusionBusyIndicator` | Busy indicator displayed while an operation is in progress. |
| `SyncfusionShadow` | Composition drop shadow applied to hosted content. |
| `SyncfusionBarcodeGenerator` | One-dimensional and two-dimensional barcode generation. |

### Ribbon

| Component ID | Description |
| --- | --- |
| `SyncfusionRibbon` | Ribbon command surface containing tabs, groups, commands, and backstage actions. |

## A2UI primitives

The combined catalog includes 34 basic A2UI catalog primitives: `Text`, `Image`, `Icon`, `Video`, `AudioPlayer`, `Row`, `Column`, `List`, `Card`, `Tabs`, `Divider`, `Modal`, `Button`, `TextField`, `CheckBox`, `ChoicePicker`, `Slider`, `DateTimeInput`, `NumberBox`, `ToggleSwitch`, `ProgressBar`, `ProgressRing`, `ListView`, `GridView`, `ItemsRepeater`, `Grid`, `Border`, `ScrollViewer`, `Expander`, `NavigationView`, `TabView`, `CalendarDatePicker`, `InfoBar`, and `AutoSuggestBox`.

These primitives can be composed with Syncfusion® adapters in the same surface. Use a unique component `id` for every component instance.

## See also

- [Overview](./overview)
- [Getting Started](./getting-started)
- [A2UI v0.9 protocol](https://a2ui.org/specification/v0.9-a2ui/)
