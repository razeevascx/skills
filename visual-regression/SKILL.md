---
name: visual-regression
description: Compare rendered UI against a screenshot, previous revision or approved baseline to find unintended visual changes.
---

# Visual regression

Use the existing screenshot suite where available. Before editing, capture affected routes with fixed fixtures, viewport, device scale, theme and browser. For changes already made, use supplied references or an isolated baseline build. Preserve working edits.

Repeat the same interactions at mobile and desktop widths. Wait for fonts, images and loading states to settle. Freeze clocks and animations consistently. Capture a second unchanged run to identify noise.

Inspect differences around changed elements and adjacent layout. Report route, viewport, state, evidence paths and expected versus unexpected changes. Recheck fixes. Keep approved snapshots intact unless asked to update them. Without a baseline, label captures as new references and flag comparison as pending.
