# egui Settings Dashboard

**Learn egui in Neovim — Episode 31**

Build a Settings Dashboard using egui's SidePanel for tab navigation with selectable_value, persistent storage with serde and eframe Storage, a Settings struct with Default for reset, radio_value for theme selection, Slider for font size/volume/tab size, and checkbox toggles across three settings categories.

## What You'll Build

A tabbed settings dashboard with:
- SidePanel tab navigation using selectable_value
- Three settings categories: Display, Audio, Editor
- Theme selection with radio_value (Dark, Light, System)
- Font size slider (10.0 to 32.0)
- Volume slider with percentage suffix (0 to 100)
- Tab size slider (2 to 8)
- Checkbox toggles for show_grid, notifications, sound_effects, word_wrap, line_numbers, auto_save
- Persistent settings saved to disk via eframe Storage
- Settings loaded from storage on app startup via CreationContext
- Reset All button to restore defaults with Default::default()
- Header panel with right-aligned Reset All button
- Match expression to render the active tab's settings

## Prerequisites

- Rust installed ([rustup.rs](https://rustup.rs))
- Basic Rust knowledge (structs, enums, closures)

## Run

```bash
cargo run
```

## Key Concepts

- `SidePanel::left()` — creates a left sidebar for tab navigation
- `ui.selectable_value()` — clickable tab labels that set the active tab
- `#[derive(Serialize, Deserialize)]` — enables Settings persistence with serde
- `impl Default for Settings` — provides sensible default values for all fields
- `eframe::get_value()` — loads saved settings from eframe Storage
- `eframe::set_value()` — saves settings to eframe Storage
- `fn save()` — eframe::App trait method called automatically on exit
- `APP_KEY` — string key used to identify stored settings data
- `CreationContext` — provides access to storage during app initialization
- `ui.radio_value()` — radio button bound to a Theme enum variant
- `egui::Slider::new()` — adjustable slider for numeric settings
- `.suffix("%")` — appends a unit label to slider display
- `ui.checkbox()` — toggle switch bound to a bool field
- `TopBottomPanel::top()` — header bar with title and Reset All button
- `Layout::right_to_left()` — right-aligns the Reset All button in the header
- `Settings::default()` — resets all settings to defaults on Reset All click
- `match self.active_tab` — renders the correct settings panel for the active tab

## Series

This is part of the [Learn egui in Neovim](https://www.youtube.com/@GoCelesteAI) series — 36 episodes teaching Rust GUI development with egui, coded entirely in Neovim.
