# ui_ecs.entpkg

Reusable data-driven GPU/JIT UI-ECS primitives for Entelechy shells, node editors, tools, and interactive applications — built purely on [`ui.entpkg`](https://github.com/Fynn-3D/entelechy/tree/main/packages/ui.entpkg).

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

### Entity Tables & Pure Pickers (`kernels/entity.ent`)
- **`UiWidget`** (`Rows<UiWidget>`): Z-ordered chrome entity component table (rect, scissor clip, Z priority, region, kind, glyph, semantic action, aux slot, cursor hint, tooltip label slot, live scalars) with `ui_pick_widget`, `ui_empty_widget`, `ui_r2v`, `ui_v2r`, and `ui_pt_in4`.
- **`UiCard`** (`Rows<UiCard>`): Sliding-window dynamic list/card/port/menu entity table with optional secondary hitbox (`aux_rect`) and precomputed scrollable height (`total_h`), plus `uc_pick_slice`, `uc_hit_slice`, `uc_find_rect`, and `uc_empty_card`.

### Pure-JIT Draw Stream & 32x32 GPU Tile Binner (`kernels/draw.ent`, `kernels/pack.ent`)
- **`UiPrim`** (`Rows<UiPrim>`) & **`UiPrimBody`** (payloaded `enum` ADT): Array-free GPU-friendly UI command stream using a 20-variant payloaded `enum` (`19` universal UI primitives + `Custom` app-extension slot) with exact-type slot reuse across `Vec4`/`IVec4`/`Int` payload fields (43 words total, zero magic `kind`/`sub` discriminants, compiler-enforced exhaustive `match`), declarative builders (`up_rect`, `up_rect_feathered`, `up_rect_shadow`, `up_slider`, `up_sharp_box`, `up_disc`, `up_ring_disc`, `up_segment`, `up_chevron`, `up_icon_*`, `up_tab`, `up_text_*`, `up_preview`, `up_sash`, `up_scrollbar`, `up_color_*`, `up_custom`), and pure-JIT 32-char ASCII/int/float/hex packers in `kernels/pack.ent`.
- **`UiTileBin`** (`Grid<UiTileBin>`): Up to 24 primitive indices per 32x32 screen tile, produced by `ui_ecs.prim_merge4@1`, `ui_ecs.prim_merge2@1`, and `ui_ecs.tile_bin@1` (using `Op::Part` single-field `rect` reads so empty primitives and tiles exit in O(1)).

### Declarative Workspace & Scrollbar Solvers (`kernels/workspace.ent`)
- **`UiDockSpec` -> `UiWorkspace`** (`ui_solve_workspace`): Single-pass declarative 4-edge docked drawer + adaptive horizontal/vertical bidirectional split-pane solver (computing drawer, header, body, pane A/B, content/list areas, stage viewport, outer/inner sashes, collapse controls, and collapsed edge whisper tab).
- **Unified Scrollbar Math**: `ui_scrollbar_thumb_v`, `ui_scrollbar_thumb_h_right`, `ui_scrollbar_drag_v`, and `ui_scrollbar_drag_h_right`.

### Theme-Agnostic SDF Chrome Primitives (`kernels/chrome.ent`)
- `ui_draw_sharp_box` — Architectural zero-radius 3-stop chromatic edge-gradient container with inner edge glow.
- `ui_draw_feathered_sash` — Wide atmospheric feathered breathing resize sash with head/tail dissolve and hover/drag bloom.
- `ui_draw_soft_chevron` — Minimalist feathered directional chevron.
- `ui_draw_scrollbar_v` / `ui_draw_scrollbar_h_right` — Hover-only head/tail-tapered chromatic gradient scrollbars.

## Performance Rule

Keep active `Rows<UiWidget>` and `Rows<UiCard>` emitters at `domain <= 64` so the entire UI-ECS control layer stays JIT-resident with zero mid-frame GPU synchronization stalls.

## Verification

```sh
entelechy check ui_ecs.entpkg/tests/ui_ecs.esn
entelechy replay ui_ecs.entpkg/tests/ui_ecs.replay --backend jit
entelechy replay ui_ecs.entpkg/tests/ui_ecs.replay --backend gpu
```

## License

MIT — see [LICENSE](LICENSE).
