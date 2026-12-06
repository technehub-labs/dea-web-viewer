# DEA Web Viewer — UX Improvements Checklist

**Source:** Design audit of v1.0.0 (live at https://technehub-labs.github.io/dea-web-viewer/) and the UX Plan at https://opendea.github.io.

**Goal:** Deliver a calmer, fully responsive way to see the whole enterprise model on every screen — navigation that never hides, canvases that fit before interaction, consistent inspection, and reliable URLs.

**Non-negotiables (from UX Plan):**
- All 7 views clickable at every width from 360 px to 2560 px
- No horizontal page scroll on mobile
- Every canvas fits its content on load
- Touch targets ≥44 px
- The URL never lies about the state it will restore

Work through every item to completion and satisfaction. Check off as done; open issues or PRs against each category as needed.

---

## 1. Critical Blockers (P0) — Navigation & Layout

Addresses unreachable views, header overlap, and total lack of responsive layout.

- [ ] **1.1 Responsive shell** (mobile foundation done in #31; full adaptive rail remains) — Replace single-row header with adaptive navigation:
  - Mobile (360–390 px): bottom tab bar (4 primary + More sheet)
  - Tablet (~834 px): icon rail
  - Desktop (1440+): labelled rail grouped Explore / Analyze / Apply
- [x] **1.2 Eliminate header overlap** — Search combobox must never cover Coverage or Viewpoints tabs at any width (reproduced at 1440/1920/2560 px)
- [x] **1.3 Mobile header height** — Cap header at ~48 px on small screens; no truncated tabs or floating “Press Esc” on touch devices
- [x] **1.4 All 7 views reachable** — Canonical SVG, Interactive, Matrix, Traceability, Catalogs, Coverage, Viewpoints clickable by mouse/touch at every tested width
- [x] **1.5 No horizontal scroll** — Mobile layouts must not induce page-level horizontal scroll

**Acceptance:** Verified at 390, 768, 1180, 1440, 1920, 2560 px; zero unreachable views.

---

## 2. Canvas & First Impression

Addresses blank first screen, overcrowded always-on labels, and failure to show the whole model at a glance.

- [x] **2.1 Fit-on-load** — Compute viewBox from content bounds on load and resize so the full model is visible without manual zoom/reset
- [x] **2.2 Semantic / progressive zoom** (discrete levels landed in #32; density tying remains) — Structure and layers visible at low zoom; labels and details appear on demand (zoom, hover, or selection)
- [ ] **2.3 Reduce label clutter** — Eliminate always-on labels that cause clipped cards and overlapping legends
- [x] **2.4 Reset actually fits** (fitToContent on reset from Phase 0) — “Reset view” (or equivalent) restores a content-fitted view
- [ ] **2.5 Performance on first paint** — Whole model visible in <1 s on typical desktop

**Acceptance:** First screen never blank; model readable at a glance; labels do not drown the structure.

---

## 3. Inspection & Interaction Consistency

Addresses inconsistent inspection flows and desktop-only drawer.

- [x] **3.1 Unified inspector** — Same inspection experience across all views:
  - Desktop: right drawer
  - Mobile/tablet: bottom sheet
  - Consistent tabs (Overview, Relationships, etc.) and actions
- [x] **3.2 Context-preserving navigation** — Selecting an entity from Matrix, Catalogs, or Traceability stays in the current view or offers a clear, reversible path (no surprise jumps)
- [x] **3.3 Touch-friendly targets** — All interactive elements ≥44 px on coarse pointers
- [x] **3.4 Hide desktop-only chrome** — Permanent “Press Esc” hint and similar keyboard tips hidden on touch devices

**Acceptance:** One inspection loop; works identically on mobile and desktop; no dead-end or confusing jumps.

---

## 4. URL State & Sharing

Addresses broken deep links and non-shareable viewpoints.

- [x] **4.1 Reliable hydration** — `?view=`, `?entity=`, `?layers=`, `?viewpoint=`, zoom, and filters restore exact state on load (no rewrite that loses the view)
- [ ] **4.2 Shareable persona surfaces** — Viewpoints (CTO, SA, BA, etc.) act as proper landing pages with clean, copyable URLs
- [ ] **4.3 Coverage prominence** — Coverage dashboard reachable and not visually alarming by default; health metrics easy to find
- [ ] **4.4 State in URL only** — No server round-trip required for shared views

**Acceptance:** Shared links restore the intended view and selection with 0% errors; viewpoints travel.

---

## 5. Guided Experiences & Empty States

Addresses dead-end Traceability and blank/unhelpful first runs.

- [ ] **5.1 Traceability presets** — First-run or empty path finder offers sample paths or guided starts instead of “No paths found”
- [x] **5.2 Canvas empty/first-run** (empty-state styles + onboarding foundation in #34) — Helpful invitation or default fitted view rather than blank or overwhelming state
- [x] **5.3 Contextual tips** (onboarding hint foundation in #34) — Dismissible, progressive tips instead of permanent keyboard hints
- [ ] **5.4 Onboarding path** — Optional light tour or “show me a good path” for new users

**Acceptance:** No dead ends; first-run success (users can see and explore the model immediately).

---

## 6. Design System & Visual Polish

Aligns product with the token-driven system defined in the UX plan.

- [x] **6.1 Token adoption** (tokens.css + import in #35) — Colors, spacing (4 px grid), radii, and motion from `tokens.css` (or equivalent) used consistently
- [x] **6.2 Typography** (contrast pass in #37) — Geist & Geist Mono (or equivalent) with defined scale; contrast ≥4.5:1
- [x] **6.3 Layer hues** — Visual hierarchy using metamodel-derived layer colors
- [x] **6.4 Reduced-motion support** — Respect `prefers-reduced-motion`
- [x] **6.5 Live components** — Buttons, search, filters, inspector match the design-system contracts

**Acceptance:** Visual consistency between plan and product; accessible contrast and spacing.

---

## 7. Additional Opportunities

> **Phase 4 note:** Foundation landed in #38 (`docs/FUTURE.md` + light theme tokens).  
> Mini-map, full dark mode toggle, keyboard polish, and the remaining Phase 4 items are recorded in [docs/FUTURE.md](docs/FUTURE.md) for later.

 (Beyond the UX Plan)

- [ ] **7.1 Mini-map** — Optional minimap for large canvases to aid orientation
- [ ] **7.2 Progressive disclosure / lazy details** — Load relationship or attribute detail on demand for performance with denser models
- [ ] **7.3 Dark mode** — Token-based dark theme toggle
- [ ] **7.4 Keyboard-first polish** — Full keyboard navigation across all views with visible focus and shortcuts that match the design system (⌘K search, etc.)
- [ ] **7.5 Export improvements** — Scoped exports that respect current filters/viewpoint
- [ ] **7.6 Accessibility audit** — Full pass against WCAG 2.2 AA (focus order, ARIA, screen-reader labels for canvas elements)
- [ ] **7.7 Success metrics instrumentation** — Track the UX Plan metrics (time-to-see-model, deep-link success, touch-target compliance) in CI or analytics

---

## Suggested Implementation Order

1. Phase 0 — Stop the bleeding: items 1.2, 1.4, 4.1, 2.1 (critical blockers)
2. Phase 1 — Responsive shell + inspection: items 1.1, 1.3, 1.5, 3.1–3.4
3. Phase 2 — Canvas craft + personas: items 2.2–2.5, 5.1–5.4, 4.2–4.4
4. Phase 3 — Design system alignment + extras: sections 6 and 7

Update this checklist as items are completed. Link PRs and issues to the relevant checkboxes.
