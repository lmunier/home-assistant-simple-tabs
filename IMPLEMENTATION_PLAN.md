# Implementation Plan

---

## Feature 1 — Finger-following drag animation

### Goal
Instead of waiting for the finger to lift before animating, the content panels translate in real time with the finger. On release, if the threshold is met the new tab snaps in; otherwise the content springs back.

### Steps

1. **Add drag-state tracking fields**
   In the class body, add private fields alongside the existing touch tracking:
   - `_dragOffsetX: number` — current live translateX offset (px)
   - `_isDraggingContent: boolean` — true once horizontal drag is confirmed and yielding to nested scroll is ruled out
   - `_dragTargetIndex: number` — index of the adjacent tab being dragged into view

2. **Pre-load adjacent card on drag start**
   In `_handleTouchMove`, once horizontal intent is confirmed (`Math.abs(deltaX) > 10` and `!_shouldYieldToNestedHorizontalScroll`):
   - Set `_isDraggingContent = true`
   - Compute `_dragTargetIndex` (next or previous visible index depending on sign of `deltaX`)
   - Call `_ensureCard(_dragTargetIndex)` so the panel DOM exists before it needs to be visible

3. **Apply live transform during move**
   Still inside `_handleTouchMove` after step 2:
   - Query the current panel element and the target panel element from the shadow DOM
   - Set `transform: translateX(${deltaX}px)` on the current panel
   - Set `transform: translateX(${deltaX + (deltaX < 0 ? containerWidth : -containerWidth)}px)` on the target panel (pre-positioned off-screen in the correct direction)
   - Set `will-change: transform` on both panels at drag start, clear it on drag end
   - Do **not** trigger any Lit state update during move — use direct DOM style manipulation for performance

4. **Ensure adjacent panel is visible during drag**
   Add a `dragging` attribute/class to the content container when `_isDraggingContent` is true. In CSS, use `.content-container.dragging .tab-panel[hidden]` to temporarily show panels that the drag exposes (use `display: block !important` scoped to this class). Remove the class on drag end.

5. **Commit or revert on touch end**
   In `_handleTouchEnd`:
   - If threshold met: clear inline transforms, clear `dragging` class, then call `_selectTab()` normally (the existing CSS keyframe animation is suppressed by also setting `_transitionDirection = 'none'` so it skips the full keyframe — the panels are already nearly in position)
   - If threshold not met: apply a `transition: transform 0.25s ease` on both panels and set both transforms back to `translateX(0)` / off-screen position, then clear everything on `transitionend`
   - In both cases: reset `_dragOffsetX`, `_isDraggingContent`, `_dragTargetIndex`

6. **CSS changes**
   - No changes to the existing `@keyframes` (click-triggered tabs still use them)
   - Add rule: `.content-container.dragging .tab-panel { display: block; }` to override `[hidden]` during drag
   - Add `cursor: grabbing` to `.content-container.dragging` for desktop fallback

7. **Guard: disable live drag when `swipe_animation` is false**
   If `_config.swipe_animation` is false, skip steps 2–5 and fall through to the existing threshold-only logic (current behaviour preserved exactly).

8. **Revision pass**
   - Remove any intermediate debug `console.log` or test variables
   - Verify `_ensureCard` is not called redundantly (guard already exists inside it)
   - Check that `will-change: transform` is always cleared — add a `finally`-style cleanup helper
   - Confirm no Lit reactive state is mutated during `touchmove` (must be pure DOM manipulation)
   - Test with `prefers-reduced-motion`: the live drag should still follow the finger (it's user-driven), but the snap/revert transition should be instant (`duration: 0`)
   - Test with `enable_swipe: false` to confirm complete bypass
   - Test with nested horizontally-scrollable elements to confirm scroll is still correctly yielded

---

## Feature 2 — Container height fixed to tallest tab

### Goal
The `.content-container` never shrinks below the height of the tallest tab panel that has been rendered so far, preventing layout jumps when switching tabs.

### Steps

1. **Add height tracking state**
   Add a private instance field (not `@state`): `_maxObservedHeight = 0` and a `_resizeObserver: ResizeObserver | null = null`.
   Not using `@state` avoids triggering a full Lit re-render on every resize tick; height is applied via direct style mutation.

2. **Create and attach the ResizeObserver**
   Add a private method `_setupHeightObserver()`:
   - Instantiate `new ResizeObserver(entries => { ... })` if `ResizeObserver` is available (guard with `typeof ResizeObserver !== 'undefined'`)
   - For each entry, read `entry.contentRect.height`
   - If `height > _maxObservedHeight`, update `_maxObservedHeight = height` and call `_applyMaxHeight()`
   - Store as `_resizeObserver`

3. **Observe each panel as it is added to the DOM**
   Call `_resizeObserver.observe(panelElement)` after every `_ensureCard()` resolution and after `firstUpdated`. Since panels are always in the DOM (just hidden), observe all existing `.tab-panel` elements in `firstUpdated`.

4. **Apply the height**
   Add `_applyMaxHeight()`:
   ```ts
   private _applyMaxHeight(): void {
     const container = this._contentEl;
     if (container && this._maxObservedHeight > 0) {
       container.style.minHeight = `${this._maxObservedHeight}px`;
     }
   }
   ```

5. **Re-observe when config changes**
   In `updated()`, when `changedProps.has('_config')`, disconnect and recreate the observer (tabs may have changed), reset `_maxObservedHeight = 0`, and call `_setupHeightObserver()` followed by re-observing all panels.

6. **Clean up on disconnect**
   In `disconnectedCallback()`, call `_resizeObserver?.disconnect()`.

7. **Make it opt-in via config flag**
   Add `fix_container_height?: boolean` to `TabsCardConfig`. Default is `false` to preserve current behaviour.
   Only set up the observer when `_config.fix_container_height === true`.
   This means zero impact on existing users.

8. **Expose in the visual editor**
   In `simple-tabs-editor.ts`, add a toggle switch for `fix_container_height` in the appearance/behaviour section alongside the existing `swipe_animation` / `enable_swipe` toggles.

9. **Revision pass**
   - Confirm `_resizeObserver.disconnect()` is called before re-creating on config change (prevent memory leak)
   - Confirm panels that are lazy-loaded after initial render are still observed: `_ensureCard` already calls `updated` via state change, so observe in the `updated` hook when `_cards` changes
   - Confirm `_maxObservedHeight` is reset to `0` and `minHeight` is cleared when `fix_container_height` is toggled off
   - Check behaviour when a tab is removed from config (observer is recreated from scratch, so stale observations are automatically gone)
   - Test with `pre-load: true` (all cards load at once — observer fires for all panels, height is stable immediately)
   - Test with `pre-load: false` (height grows as tabs are visited for the first time — acceptable progressive behaviour, document in README)
   - Remove the `fix_container_height` option if the implementation proves stable enough to enable by default; update the revision notes accordingly
