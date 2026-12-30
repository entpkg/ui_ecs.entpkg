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

Depends only on Entelechy's built-in `ui.entpkg` atom package.

## What It Provides

### Entity Tables & Pure Pickers (`kernels/entity.ent`)
- **`UiWidget`** (`Rows<UiWidget>`): Z-ordered chrome entity component table (rect, scissor clip, Z priority, region, kind, glyph, semantic action, aux slot, cursor hint, tooltip label slot, live scalars) with `ui_pick_widget`, `ui_empty_widget`, `ui_r2v`, `ui_v2r`, and `ui_pt_in4`.
- **`UiCard`** (`Rows<UiCard>`): Sliding-window dynamic list/card/port/menu entity table with optional secondary hitbox (`aux_rect`) and precomputed scrollable height (`total_h`), plus `uc_pick_slice`, `uc_hit_slice`, `uc_find_rect`, and `uc_empty_card`.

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
