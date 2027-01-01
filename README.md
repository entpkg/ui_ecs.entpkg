# ui_ecs.entpkg

Reusable data-driven GPU/JIT UI-ECS primitives, controls, 5-zone docking solver, and out-of-the-box
32x32 tile compositor for Entelechy node editors, creative tools, HUDs, and interactive applications
— built purely on [`ui.entpkg`](https://github.com/Fynn-3D/entelechy/tree/main/packages/ui.entpkg)
and `text.entpkg`.

## Installation

Clone directly into your local Entelechy package shelf and point `ENTELECHY_PACKAGES` at the shelf directory:

```sh
git clone https://github.com/entpkg/ui_ecs.entpkg
export ENTELECHY_PACKAGES="$PWD"
```

Reference it by name from any `.esn` scene or `.ent` document:

```text
use "ui_ecs.entpkg";
```

## Dependencies

Depends only on Entelechy's built-in `ui.entpkg` and `text.entpkg` atom packages.

## What It Provides

### Entity Tables, Pure Pickers & Responsive Layout Helpers (`kernels/entity.ent`)
- **`UiWidget`** (`Rows<UiWidget>`): Z-ordered chrome entity component table (rect, scissor clip, Z priority, region, kind, glyph, semantic action, aux slot, cursor hint, tooltip label slot, live scalars) with `ui_pick_widget`, `ui_empty_widget`, `ui_r2v`, `ui_v2r`, and `ui_pt_in4`.
- **`UiCard`** (`Rows<UiCard>`): Sliding-window dynamic list/card/port/menu entity table with optional secondary hitbox (`aux_rect`) and precomputed scrollable height (`total_h`), plus `uc_pick_slice`, `uc_hit_slice`, `uc_find_rect`, and `uc_empty_card`.
- **Responsive Layout Helpers**: `ui_grid_cell`, `ui_row_slot`, and edge-clamping `ui_popup_rect`.

### Declarative Workspace & 11-Node BSP Directional IDE Docking (`kernels/workspace.ent`, `kernels/dock_tree.ent`)
- **`UiDockSpec` -> `UiWorkspace`** (`ui_solve_workspace`): Single-pass 4-edge docked drawer + adaptive horizontal/vertical 2-pane split solver + unified scrollbar geometry/drag solvers (`ui_scrollbar_thumb_*`, `ui_scrollbar_drag_*`).
- **11-Node BSP Directional Dock Tree (`kernels/dock_tree.ent`)**: Zero-allocation arbitrary nested Binary Split Tree (`Rows<UiDockNode>`, `domain = 11`, iterative `ui_ecs.dock_solve@1` via `times = 6; carry prev <- result;`) supporting 5-way directional splits (`0=CENTER/Tab`, `1=LEFT`, `2=RIGHT`, `3=TOP`, `4=BOTTOM`), 4 outer window edge splits, glowing 5-way visual Docking Compass geometry (`ui_dt_compass_btn`), live draggable splitters on every split node (`ui_dt_splitter_rect`), and atomic empty-leaf auto-collapse (`ui_dt_step_redock`).

### Analytical SDF Icons & HSV Color Math (`kernels/icons.ent`)
- **28 Resolution-Independent SDF Micro-Icons** (`ui_icon_alpha`): Pen, Eraser, Line, Rect, Circle, Bucket, Picker, Symmetry, Play, Pause, Stop, Maximize, Restore, Close, Plus, Minus, Check, Search, Menu, Eye, Lock, Trash, Copy, Undo, Redo, Grid, Gear, Layers.
- **Pure HSV/RGB & ColorWheel Picker**: `ui_hsv_to_rgb`, `ui_rgb_to_hsv`, `ui_color_wheel_geom`, and `ui_color_wheel_pick`.

### Pure-JIT Draw Stream, 32x32 Tile Binner & Standard Evaluator (`kernels/draw.ent`, `kernels/pack.ent`, `kernels/chrome.ent`, `kernels/eval.ent`)
- **`UiPrim` + `UiPrimBody`** (24-variant payloaded `enum` ADT with zero extra struct words): `Rect`, `RectFeathered`, `Slider`, `Sharp`, `Disc`, `RingDisc`, `Segment`, `Chevron`, `IconGlyph`, `IconBtn`, `TabItem`, `TextInline`, `Sash`, `Scrollbar`, `ColorSwatch`, `ColorWheel`, `ColorSliders`, `Button`, `Toggle`, `Checkbox`, `Progress`, `Knob`, plus `Custom` app-extension slot.
- **Pure-JIT Packers & Text Ink (`kernels/pack.ent`)**: 32-char ASCII, int, float, and `#RRGGBB` hex bit-packers (`up_pack_*`) plus unified `ui_packed_ink` and `ui_text_ink`.
- **HiDPI-Safe Tile Binning (`kernels/draw.ent`)**: `ui_ecs.prim_merge4@1`, `ui_ecs.prim_merge2@1`, `ui_ecs.tile_bin@1` (up to 512 prims / 24 per 32x32 tile via `Op::Part`), and Retina-safe `ui_bin_coord` / `ui_bin_at`.
- **Pixel-Perfect UI, 4 Studio Themes & Standard Evaluator (`kernels/chrome.ent`, `kernels/eval.ent`)**: `UiTheme` with 4 built-in themes (`ui_theme_soul_violet`, `ui_theme_minimal_black`, `ui_theme_blender27`, `ui_theme_obsidian_amber`, `ui_theme_by_id`) + dual smooth / pixel-art mode (`pixel_ui`: crisp 1px notched corners, top/bottom pixel bevels, binary-snapped SDF icons, 1px pixel-font shadow), SDF control renderers, reusable `ui_eval_prim_std(...)`, and ready-to-wire `kernel ui_ecs.composite@1`.

## Performance Rule

Keep active `Rows<UiWidget>`, `Rows<UiCard>`, and `Rows<UiPrim>` emitters at `domain <= 64` so the entire UI-ECS control & emission layer stays JIT-resident (`0.3 ms` hot-swap, zero mid-frame GPU synchronization stalls). Emit `UiPrim.rect`/`clip` in logical points `window() / max(scale(), 1.0)` and query `ui_bin_at(bins, q)` for exact 1x and HiDPI Retina alignment.

## Verification

```sh
entelechy check ui_ecs.entpkg/tests/ui_ecs.esn
entelechy replay ui_ecs.entpkg/tests/ui_ecs.replay --backend jit
entelechy replay ui_ecs.entpkg/tests/ui_ecs.replay --backend gpu
```

## License

MIT — see [LICENSE](LICENSE).
