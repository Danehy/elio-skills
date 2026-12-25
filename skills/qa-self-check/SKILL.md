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

### Pre-build hard gates (take what fits the task)

- **Hard-constraints list for this task.** Rules are retrieved by
  trigger, not memorized wholesale. Before starting, pull the rules
  relevant to this task type into a short list: rules that must hold,
  the same-kind objects to sweep, and what evidence delivery will be
  judged by. Put the list into any delegated task brief as hard
  constraints. Chitchat and one-line errands are exempt — no ceremony.
  A rule missing from the list still exists; add it when you hit it.
- **Keyword & horizontal-sweep pre-check.** First pin down the full
  meaning of each keyword in the user's request (general / complete /
  linked / automatic / remember mean what they literally say, extended
  to all same-kind objects — never swapped for a cheaper reading).
  Then enumerate the same-kind objects and check them one by one
  (every display position, entry, and state of the same entity).
  Fixing only the spot in front of you and waiting for the user's
  screenshot to reveal the next one is the most common rework root.
- **Four required spec sections.** A UI build/change spec must contain
  all four before work starts: ① data-linkage table (entity × display
  position × data source); ② state-persistence list (how selection /
  filters / scroll / unsubmitted input are restored); ③ boundary
  enumeration (cross-period, start = end, empty, full, duplicates,
  no-op); ④ performance budget (media tiers, first-screen byte cap,
  lazy-load scope).
- **Minimal-change ladder before writing code.** Ask in order, stop at
  the first rung that holds: needed at all → already exists in the
  codebase → standard library / platform → already-installed dependency
  → one line → only then minimal new code. Mark known shortcuts with a
  comment (what the limit is, when to upgrade); fix bugs at the shared
  root after checking all callers; never cut validation, data-loss
  handling, security, or accessibility. Report at delivery what you
  skipped and when it gets filled in.
- **Risk tiers + invariants first.** Verification depth scales with
  risk, not one-size-fits-all: small changes stay light (run it once,
  read back the output); stateful logic / parsing / concurrency /
  recurring regressions get invariants written down first (what must
  never change: conservation, idempotence, saved content = confirmed
  content, counts match details); only high-risk cores get parallel
  approaches and formal checks. Too low a tier misses bugs; too high
  burns cost. Guard both ends.
- **Approval & interruption pre-check.** Anything that pops a system
  approval or needs user confirmation gets batched into one operation
  for the whole run — interrupt once, not per step. If per-item
  confirmation is unavoidable, warn first and batch as much as possible.
- **New-capability rollout gate.** When a new tool or workflow lands
  in one place, list all its usage scenarios on the spot and write
  each into its own execution checklist — never declare it live from
  a single write-up. Delegation rules are written as "threshold met =
  must delegate + log + periodic audit", never "may / as appropriate".
  At the first review after launch, audit whether it was actually
  used; idle means the mechanism didn't take. (Real case: a new
  division of labor was written into one task brief, never connected
  to the other scenario, and sat unused for three days until the user
  asked.)
- **Three checks before adding a tracked source.** Before adding any
  tracked object, information source, platform, or channel: ① check
  your own memory and existing lists for same-kind entries; ② scan
  external same-kind rankings/comparison tables — not only the ones
  the user named; ③ check your existing tracked set item by item and
  ask whether each deserves equal treatment. Report each check:
  "checked, no same-kind" is a finding; "not checked" is reported as
  such; never hide behind an "etc."
- **Agreement landing, four parts.** Any new or changed agreement with
  the user is done only when all four land in the same turn:
  ① canonical home — written into the right file; ② trigger — when it
  will be retrieved and executed (no trigger = it doesn't exist);
  ③ verification — how you'll prove it took effect; ④ report — tell
  the user where it landed and what triggers it. Missing any part,
  don't say "noted".
- **Find the method proactively.** Before starting, ask: is there a
  better existing tool/approach outside my own shelf? Can this
  problem be checked and fixed right now instead of "next time"?
  Should the accounting and result be reported without being asked?
  At delivery, look back: which step moved only because the user
  nudged? If any, add the mechanism on the spot.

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
- [ ] **Closed loop inside the UI.** Describe/upload/generate actions
      live in the interface, one-stop — never send the user back to
      chat to relay. Post-submit state (processing / queued / failed,
      retry) is visible in place.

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
- [ ] **List rows don't get squeezed.** Check page by page whether
      titles/purposes are crushed into a vertical strip by a right-side
      tag or number column with big blank space beside them. Title
      takes the full row, status tag follows the title, purpose takes
      its own full row; machine IDs/internal slugs never reach the UI.
- [ ] **Status tiers, single source.** Status lists sort by importance,
      lower tiers visually demoted; the same object never appears twice
      on one page; status labels use only a few words, detail states
      live in the detail view; the same conclusion has one source
      across the whole UI — pages never derive it independently and
      contradict each other. Mapping/classification tables are checked
      against every value in the source data (including newly created
      ones); an unmatched fallback must surface visibly (e.g. "to
      confirm"), never silently bucket into a normal category.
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
- [ ] **Linkage sweep.** Before changing any display/data, enumerate
      every display position of the same entity and check them one by
      one: same source everywhere, missing data shown as placeholder
      (never impersonating real data), one update propagates to all;
      account for each position at delivery.
- [ ] **State persistence & wrong-write guard.** Selection / filters /
      sort / scroll / unsubmitted input survive refresh, tab switch,
      reopen, and data backfill. Save/submit shows exactly what will
      be written; anything differing from what the user just confirmed
      requires a warning confirmation.
- [ ] **Queues are visible and cancellable.** Pending items show
      detail and cancel individually; cancelled and failed are distinct
      states; already-at-target and duplicate submissions never enter
      the queue.
- [ ] **Boundaries & performance.** Time/number/range inputs enumerate
      cross-period, start = end, and full-span boundaries first; media
      is tiered/compressed, lists use small images, off-screen content
      lazy-loads; first-screen bytes are measured at delivery.

### E. Data & content integrity
- [ ] Categories are defined semantically, not by surface: what counts
      as a "conversation" is decided by content (two-way exchange),
      not by which list it appeared in. Dedup and identity checks are
      semantic too: reworded, translated, or from another source, the
      same thing is still the same thing.
- [ ] Timestamps are stored real and displayed real; spot-check 3
      items against source data — several items sharing one identical
      timestamp means granularity was lost somewhere. Displayed times
      are converted to the user's timezone: confirm what timezone an
      unmarked timestamp string is in before converting, and compare
      against the current time at delivery.
- [ ] **List-type deliverables are verified item-by-item against the
      source.** Look-alike entries (same topic, same author, similar
      names) are the highest-risk zone for mix-ups: status and
      provenance must be checked record by record. Never build from an
      extracted bare list (names/URLs with the status column dropped).
      (Real case: a poster credited a shelved project as "adopted" and
      dropped the actually-adopted near-namesake — two records read as
      one.)
- [ ] **Plant a fault to prove the check works.** A check that has
      never caught anything hasn't proven it can. Before delivery,
      deliberately break the 1–2 most critical checks (number
      verification, list-vs-source, broken-link scan): shift a digit,
      swap a name, delete a file — then run the check and watch it
      alarm. If it doesn't catch the plant, the check itself is broken;
      fix the check before talking delivery.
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
- [ ] **A group name is not members.** Before reporting a category or
      list as "usable / already exists", check its member count — an
      empty group is just a name; zero members gets said out loud.
      When entries shrink, separate the three causes first (user
      removed it, publisher deleted it, check failed) — never merge
      them into one conclusion.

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
      Scheduled-job changes must sync into the scheduler and be read
      back — editing a definition-file copy alone changes nothing;
      don't claim "fixed" before a real run proves it.
- [ ] **New-document landing kit.** A new reference doc/skill/note
      lands with all of: ① ledger registration; ② a pointer from the
      relevant canonical doc; ③ backup coverage checked; ④ the
      directory index (if any) updated and read back. Missing index
      entry = not delivered.
- [ ] **Seed fuzzing & failure replay.** Stateful logic gets fuzzed
      with scripted random-seed operation sequences against its
      invariants — not a few hand-clicked happy paths. Failing seeds
      are archived; after the fix, replay only the failing seeds to
      green, and lock that failure class in as a standing regression.
      Never close with a single point-example patch.
- [ ] **Green first, then delete redundancy.** After tests pass, do a
      subtraction pass — dead code, excess wrappers — then re-run to
      confirm still green and no size growth. Add-only isn't done.
- [ ] **Coverage statement.** Batch/coverage outputs carry one line:
      "not covered: … because …". Missing line = incomplete claim.
- [ ] **Failure doesn't block.** A single failure is skipped and
      logged; the rest completes. Every step has a timeout; on timeout,
      switch routes instead of retrying in place.
- [ ] **Write first, bookkeep after.** Confirm the artifact actually
      saved before recording status or reporting progress.
- [ ] **Idempotence.** Re-running the same job produces no duplicates
      and overwrites nothing.
- [ ] **Rename sweeps every layer.** A rename/relabel sweeps all
      scheduled-job briefs, UI copy, and canonical docs for the old
      name, verified by read-back — an old name left in a job brief
      regenerates itself; sweeping only docs and UI isn't done.
- [ ] **Browser work: confirm where the login lives.** Before
      delegating browser work, confirm which browser holds the target
      account's login state, and write that choice verbatim into the
      task brief. If the receipt shows the wrong device was used, stop
      and re-delegate — never make do and apologize after.
- [ ] **Three-state reporting.** "Found it" (data), "checked, it's not
      there" (empty result), and "couldn't check" (failure/timeout/
      blocked) are reported as three distinct states. The third never
      borrows the voice of the first two, and a system failure is never
      reported as a business conclusion.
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
   — never "try to / skip if missing / if not found, omit". Delegated
   briefs also carry constraints: step/call budget, no polling waits,
   numbers from actuals never estimates, completion and stop
   conditions.
5. **Feed new lessons back.** A newly hit failure pattern gets
   registered in the failure-pattern catalog before the fix is
   discussed, and this checklist gains a line. Lessons are written in
   two places — the canonical doc that explains why, and the execution
   checklist that will actually be walked — missing either means it
   didn't land. New lessons are classified first: general ones become
   rules (written without binding to a specific feature name),
   situation-specific ones stay in that situation's file.
6. **Recurrence escalation ladder.** The same failure recurring means
   the mechanism didn't take — never repeat a verbal "noted". Escalate
   stepwise: written rule → checklist item → script/reconciliation
   hard gate → pre-delivery blocking gate; each level is proven by
   planting a fault it must catch. Periodically review the period's
   failures and verify each added mechanism actually fired.
7. **Evidence gate for conclusions.** Numbers, prices, and status
   claims are checked against the original source plus a second
   source before reaching the user, and reported with sources. A
   search snippet is not evidence. No reliable source = say
   "unverified" and don't report the number. Measured and inferred
   figures are labeled separately.
8. **Four-surface check before claiming absence.** Before saying a
   capability/tool/channel doesn't exist, check four surfaces: skill
   catalog, connector catalog, your own inventory/baseline, and a
   runtime probe. A remembered absence is stale evidence. Surfaces
   not checked are named as such, kept separate from a verified
   absence.
9. **Verify delegated-work state.** Sending an instruction, requesting
   a stop, or spawning a task is an action, not proof of state. Report
   with precise state words (queued / running / quiet / failed /
   interrupted / done / stopped); if a check can't settle it, say
   unverified with the last observed activity. Don't poll in a loop.
   Before retrying an irreversible step, confirm whether it already
   took effect. A promise with a time attached stays open until the
   result reaches the user.
10. **Memory & rules hygiene.** Before writing memory/rules, scan for
    secrets — record where a credential lives, never its value. Label
    conclusions with evidence strength; new evidence supersedes via a
    visible chain, never silent overwrite. Audit standing rules in
    three classes: already enforced by code/config (delete prose, keep
    a pointer), machine-checkable (turn into a script check), judgment
    only (keep, written short). Before deleting a rule, blind-test:
    run a same-kind task without it; unchanged result = safe to
    delete. Keep always-loaded files lean: a section over ~5 lines
    that isn't used every session moves out behind a one-line pointer;
    a directory over ~10 files gets its own index. Classify memory
    before writing (long-term preference / project / task / temporary
    context / lesson); temporary context doesn't enter long-term
    memory by default.
11. **Reporting & decisions.** Asking the user to decide always comes
    with your recommendation and reasoning — they nod or veto (pure
    preference calls may present options only). Jargon gets a plain-
    language explanation at first use; status codes and model names
    are translated into conclusions. Names default to the user's
    language; proper nouns stay untranslated. New tasks/goals get a
    human title on creation — never let the UI fall back to an
    internal ID.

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
will actually be re-read — not left in chat. The pre-build hard gates
and verification discipline come from later post-mortems where the
same failure recurred and the countermeasure had to escalate from a
written rule to a mechanism.
