---
name: qa-self-check
description: |
  A pre-delivery QA checklist for your own agent's work — pages, cards,
  apps, scripts, scheduled jobs, and documents. It hunts usability bugs
  (entry semantics, scroll/gesture behavior, layout hierarchy, state
  lifecycle, data integrity, light/dark modes), not security
  vulnerabilities. Verdicts are PASS / HOLD only.
  Use before delivering any UI, and after changing scripts, jobs, or
  document layouts.
---

# QA Self-Check

**English** | [简体中文](SKILL.zh-CN.md)

> This checklist assumes you keep two canonical documents of your own:
> a **design reference** (your standing UI/design rules) and a
> **failure-pattern catalog** (every recurring way your deliverables
> have gone wrong, with the countermeasure for each). This skill is the
> runnable procedure that compresses them; where they conflict with
> this file, the canonical documents win. A HOLD verdict must list
> "what to change + how to re-verify" for each item — never soften it
> into a list of suggestions.

## Phase 1 — Before building (think first, prevent rework)

Walk the user's path end-to-end, in the user's shoes, before writing
anything. Three segments, none optional:

1. **Entry semantics & division of labor.** Does the new entry/feature
   duplicate or fight an existing one? (Real case: an "all
   conversations" view absorbed one-way messages and ended up competing
   with the existing "messages" view.)
2. **State lifecycle.** How is content surfaced → read → found again
   afterwards? All three legs need a path. (Real case: unread badges
   shipped, but no way to find a conversation again after reading it.)
3. **Scale rehearsal.** At 10× the data, how does the user browse,
   search, filter? Pagination/search/filtering get designed in now,
   not after the list becomes unusable.

Then the master question: **what is the user here to do 80% of the
time?** If the primary function isn't settled, don't build. (Real case:
a detail page promoted chat to the main block and folded the article
away — while users opened it ten times out of nine to read the article.)

4. **Hierarchy in three tiers + a one-line brief.** Split modules into
   primary / secondary / decoration. Primary gets the dominant visual
   weight; secondary is demoted (smaller, dimmer, folded); decoration
   is deleted when in doubt. Before building, write one line: "core
   task X / primary block Y / secondary Z demoted to … / because …".
   If you can't write it, don't build. Every module added mid-build
   must answer "does this serve the core task?". No flat layouts, no
   non-core module occupying the first screen's visual center, the
   core block must be visible at first glance.

## Phase 2 — Pre-delivery checklist (UI)

### A. Entries & default views
- [ ] From every entry point, the default view matches that entry's
      intent (list entry → content; notification entry → conversation).
      Multiple entries to the same page: verify each, no blanket rule.
- [ ] Overlays/secondary pages have complete close paths: close button,
      tap-on-scrim, swipe-down (drawers with a handle must drag-close)
      — at least two of the three. Closing returns to the previous
      scroll position.
- [ ] **Nested overlays have a navigation stack.** List → detail must
      not unmount the list. There is a back path (back button + edge
      swipe); back goes up exactly one level, ✕ closes fully; the
      underlying layer's scroll/search/filter/sort state is restored
      verbatim; z-index order is checked layer by layer.
- [ ] No dead ends: in every state the user has an obvious next step or
      a way back.

### B. Scrolling & gestures (the disaster zone — test every item live)
- [ ] **Scroll isolation for overlays.** On iOS, CSS-only background
      freezing (overflow / position: fixed) fails. Intercept at the
      gesture layer: a swipe is allowed through only when the finger is
      on a scrollable region that can still scroll in that direction;
      every other swipe is killed on the spot and never reaches the
      background page. (Settled conclusion, verified on a real device.)
- [ ] Nested scrollers are independent: panel scrolls the panel, list
      scrolls the list — no driving each other, no overlap artifacts.
- [ ] Swiping a region whose content doesn't fill the screen must not
      move any other layer.
- [ ] Drag-to-close doesn't fight the scroll guard: swipes starting on
      the handle/header belong to close; ~1/3 drag closes, less springs
      back; the motion tracks the finger without stutter.
- [ ] Persistent controls (inputs, send buttons) stay pinned and are
      never covered by other floating elements.

### C. Layout & hierarchy
- [ ] The primary function takes at least 2/3 of the visible area.
      Supporting text, filters, and sorting get compressed (one line
      of explanation, one row of filters). Supporting elements hogging
      the screen = HOLD. (Real case: a filter block took half the
      screen and squeezed the main list into a strip at the bottom.)
- [ ] Detail-page controls: checkable state/action buttons sit above
      the body text and fit in **one row** (shrink type and spacing,
      never wrap into two rows); provenance/external links are small
      and live at the end of the text, never as big buttons in the
      visual center; in an input row, the send button is vertically
      centered with its icon+label centered inside it.
- [ ] Sticky/floating layers never cover body content — check through
      the whole scroll range.
- [ ] Safe areas & keyboard: notches and home indicators don't cover
      controls; the keyboard doesn't hide the input or what's being
      read.
- [ ] Media reserves its space before loading (no layout jumps);
      broken images have a fallback, never an empty hole.

### D. State & feedback
- [ ] Every state exists and is finished: loading, empty, error,
      timeout, offline, selected, focused, disabled.
- [ ] Every action has a visible result: success feels confirmed;
      failure gives a reason and a retry path. Never "tapped, nothing
      happened".
- [ ] Idempotence against double-taps/double-submits; destructive
      actions have confirmation or undo.
- [ ] Deletions consider their dependents: after a delete, do lists,
      counters, or sync jobs pointing at it become orphans? When a
      delete races a write, decide in advance which one wins.
      (Real case: message deletion vs. an incoming reply write —
      ruled "deletion wins".)

### E. Data & content integrity
- [ ] Categories are defined semantically, not by surface: what counts
      as a "conversation" is decided by content (two-way exchange),
      not by which list it appeared in.
- [ ] Timestamps are stored real and displayed real; spot-check 3
      items against source data — several items sharing one identical
      timestamp means granularity was lost somewhere.
- [ ] **List-type deliverables are verified item-by-item against the
      source.** Look-alike entries (same topic, same author, similar
      names) are the highest-risk zone for mix-ups: status and
      provenance must be checked record by record. Never build from an
      extracted bare list (names/URLs with the status column dropped).
      (Real case: a poster credited a shelved project as "adopted" and
      dropped the actually-adopted near-namesake — two records read as
      one.)
- [ ] Search covers body text, not just titles; filters compose;
      sort orders are labeled honestly.
- [ ] **No invisible list caps.** Compare total data volume against
      per-fetch limits before delivery; growing lists must paginate or
      continue loading. A hard-coded cap that silently hides older
      data from lists and search = HOLD. (Real case: a 100-item cap
      over 342 records made two-month-old content unfindable.)
- [ ] The same fact appears exactly once per page.
- [ ] External images are self-hosted or have a fallback verdict —
      dead links never ship disguised as fine.

### F. Motion
- [ ] Secondary pages share one light entrance (slight scale-up +
      rise + fade, ~0.25s, a touch of spring) and close by reversing
      it. No page hard-cuts while others animate; no big fly-ins.
- [ ] Entrance motion plays once, never loops for attention; gestures
      can interrupt animation.
- [ ] **Motion restraint:** high-frequency paths (list ↔ detail,
      tab switches, back) use light or no motion — judge by "would
      this annoy me the 20th time?". Save animation for rare moments.
- [ ] **Performance red lines:** never transition root font size or
      global layout properties (per-frame full-page reflow = jank +
      background "breathing"); when layers stack, only the top layer
      moves, the background stays still.

### G. Dual mode & readability
- [ ] Check light and dark modes separately: on a light background,
      text color is pinned dark — never let text follow the theme to
      white-on-light.
- [ ] Per-page font-size settings (if the product has them) apply
      instantly without breaking layout; the largest size doesn't
      overflow or cover anything.
- [ ] Touch targets are generous (~44px) and don't mis-tap neighbors;
      long text has a truncation/expansion strategy.

## Phase 2b — Pre-delivery checklist (scripts / jobs / documents)

- [ ] **Read-back verification.** "It's set / it's changed" counts only
      after re-reading the target file or job body as it actually is.
- [ ] **Coverage statement.** Batch/coverage outputs carry one line:
      "not covered: … because …". Missing line = incomplete claim.
- [ ] **Failure doesn't block.** A single failure is skipped and
      logged; the rest completes. Every step has a timeout; on timeout,
      switch routes instead of retrying in place.
- [ ] **Write first, bookkeep after.** Confirm the artifact actually
      saved before recording status or reporting progress.
- [ ] **Idempotence.** Re-running the same job produces no duplicates
      and overwrites nothing.
- [ ] **Document layout.** Content coverage is checked item-by-item
      against the source (dropped content or rounded-down key numbers
      = not delivered); page images are inspected for orphan
      lines/words and figures split across pages; one type/color
      system throughout.

## Phase 3 — Verification discipline (what counts as "verified")

1. **No PASS from static screenshots.** Scroll, gesture, and motion
   verdicts require actually driving it — real swipes, real taps, the
   full flow once through. (Real case: a sandbox screenshot "passed" a
   layering bug that a real-device swipe disproved in seconds.)
2. **Sandbox verifies logic; the real device verifies feel.** For what
   a sandbox can't reproduce (e.g. iOS touch-scroll chains), report
   "logic verified, feel pending real device" — the user's device is
   the final word. Never pre-celebrate.
3. **Verify against the source.** When a worker/subagent reports "no
   X / done / covered", spot-check at least one claim against the
   original page, raw data, or physical artifact before believing it.
4. **No wiggle words in instructions.** Quality-critical steps in task
   briefs are written as "must do + verify + self-check after writing"
   — never "try to / skip if missing / if not found, omit".
5. **Feed new lessons back.** A newly hit failure pattern gets
   registered in the failure-pattern catalog before the fix is
   discussed, and this checklist gains a line. Lessons that live only
   in chat don't count.

## Output format (goes in the delivery report, not a separate essay)

- Verdict: PASS, or HOLD + the must-fix list (each item = the change
  + its re-verification method).
- State how things were verified: what was actually driven, what was
  sandbox-only, what awaits a real device.
- Name the deliberate product choices already serving the user, so a
  later revision doesn't blindly undo them.

## Provenance

Distilled from a personal agent's delivery history: a run of UI rework
on a personal feed app (layering bugs, iOS scroll failures, inverted
hierarchy), a poster mix-up between near-identical project names, and
the standing rule that lessons must be written into the checklist that
will actually be re-read — not left in chat.
