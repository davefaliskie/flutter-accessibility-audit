---
name: flutter-accessibility-audit
description: >-
  Run an AI-assisted first-pass accessibility audit of a Flutter app, focused on how the app
  actually works with screen readers (VoiceOver on iOS, TalkBack on Android). Use this skill
  whenever the user asks to audit accessibility, review a screen or widget for screen reader
  usability, check or fix VoiceOver or TalkBack support, add or improve semantic labels, or
  create a VoiceOver test plan — and whenever accessibility, a11y, Semantics widgets, or screen
  readers come up while working on Flutter UI code, even if the user never says the word
  "audit."
---

# Flutter Accessibility Audit

An AI-assisted **first pass** at finding accessibility problems in a Flutter app — so common
issues get caught by a tool instead of by a blind user who just wanted to use the app.

## Purpose — and honest limits

This skill audits Flutter code for practical screen reader problems: missing labels, missing
roles, fragmented focus, invisible state, silent state changes, and overlays that strand
VoiceOver focus. It produces a structured report, applies only the safest fixes, and generates a
manual test plan for everything else.

**What this skill is not.** It is not a compliance checker, and it does not make an app
"accessible." A static audit cannot tell you whether a screen *makes sense* when experienced as
a sequence of spoken announcements. Three things this skill can never replace:

1. **Manual screen reader testing.** Turn VoiceOver on and use the app with your eyes closed.
   Every audit this skill produces ends with a test plan for exactly that.
2. **Feedback from real screen reader users.** They will find friction you cannot imagine —
   not because the code is wrong, but because the *experience* is wrong.
3. **Product judgment.** Whether a card should be one swipe or four, what an announcement
   should say, which actions belong in the rotor — these are design decisions, not lint rules.

Keep the report honest: after applying fixes, say "the common mechanical issues are addressed;
manual testing is still required," never "this screen is now accessible."

## Commands

These are natural-language commands, not CLI commands. When the user says something like:

| Command | What to do |
|---|---|
| `audit accessibility` | Audit the whole app (or a named directory) against the full checklist below. Output the report format. Change no code. |
| `review this screen for screen reader usability` | Deep-dive one screen: read the full widget tree, simulate the swipe order aloud in the report ("VoiceOver will read: …"), and audit against the checklist. |
| `fix safe accessibility issues` | Apply ONLY fixes allowed by the Safe Fix Policy, list every change made, and re-emit the remaining issues as a to-do list. |
| `create voiceover test plan` | Generate a filled-in copy of the Manual Test Plan template for a specific screen or flow, using the app's real feature names. |

## How to run an audit

1. **Map the interactive surface.** Find where users tap, drag, and read:
   ```
   grep -rn "IconButton\|FloatingActionButton\|GestureDetector\|InkWell" lib/
   grep -rn "Semantics\|semanticLabel\|MergeSemantics\|ExcludeSemantics\|CustomSemanticsAction" lib/
   grep -rn "showModalBottomSheet\|showDialog\|showCupertinoModalPopup\|SnackBar" lib/
   ```
   The second grep matters as much as the first: existing `Semantics` usage tells you the
   project's conventions (localization of labels, wrapper widgets, naming). Match them.
2. **Read whole screens, not grep hits.** Semantics problems are structural — a perfectly
   labeled button inside an `ExcludeSemantics` region is still invisible. Judge each widget in
   the context of its ancestors.
3. **Walk the checklist** (next section) per screen, starting with the app's core flows.
4. **Simulate the swipe order.** For each audited screen, write out what a screen reader user
   hears, first swipe to last. This surfaces fragmentation and ordering problems that no
   single-widget check will catch.
5. **Emit the report** in the exact format defined below. Only touch code if the user asked for
   fixes, and then only within the Safe Fix Policy.

## What to check (audit scope)

### 1. Labels and roles

- `IconButton` / `FloatingActionButton` / icon-only controls with no `tooltip` or semantic
  label. An unlabeled icon button reads as "button" — the user must activate it to learn what
  it does.
- `GestureDetector` / `InkWell` / custom tappable areas with no `Semantics(button: true)`.
  Without a role, the element may be read as plain text; the user never learns it's actionable.
- **Label without role**: a `Semantics(label: …)` that is tappable but not marked `button:
  true` is announced but not obviously actionable — check role and label together.
- Missing `hint` (what happens on activation) and `value` (current setting) where the label
  alone is ambiguous.
- Watch for the *same control being accessible in one code branch and not another* — e.g. a
  widget with a labeled "premium" variant and a bare `InkWell` fallback. Audit every branch.

### 2. Decorative content

- Decorative `Icon`s and `Image`s exposed to the screen reader add noise or, worse, read as
  cryptic filenames. Use `Image(..., excludeFromSemantics: true)`, `Icon(...)` with no label
  inside an excluded region, or wrap in `ExcludeSemantics`.
- Avatars and thumbnails that merely repeat the adjacent text label should be excluded.
- Chevrons, dividers, background animations: exclude them, but verify what actually leaks —
  some widgets (e.g. many animation players) emit no semantics node at all, so don't add
  wrappers that do nothing.

### 3. Grouping and focus order

- **The "four swipes per card" problem**: a card with avatar + title + subtitle + timestamp +
  chevron as five separate nodes forces five swipes to pass one item. In a 50-item feed that is
  250 swipes. Collapse composite tappables into one node: parent
  `Semantics(container: true, label: …)` with the visuals in `ExcludeSemantics`, or
  `MergeSemantics` for simple text rows.
- Focus order should match logical priority, not build order. Use `OrdinalSortKey` sparingly
  and deliberately when the default traversal reads the screen in a confusing sequence.
- Controls inside slivers can become unreachable when scrolled outside the render cache. Recent
  Flutter versions provide `SliverEnsureSemantics` to keep a sliver's semantics alive; also set
  `semanticChildCount` so list position ("item 4 of 30") is meaningful.

### 4. State that only exists visually

- Selected, playing, paused, loading, disabled, expanded, collapsed, error — if the state is
  shown by a color or icon swap only, a screen reader user cannot perceive it. Expose it via
  `Semantics(selected: …)`, `enabled: …`, `toggled: …`, or by changing the label itself.
- Buttons whose icon changes with state must change their spoken label too (see Patterns).
- **The exclusion trap**: hand-written parent labels + `ExcludeSemantics` are a great pattern,
  but every piece of state inside the excluded region vanishes. When you exclude visuals,
  re-check that progress bars, badges, unread dots, and status pills inside them made it into
  the parent label. This is the most common regression in codebases that otherwise do
  everything right.
- Loading buttons: if `isLoading` disables a button and shows a spinner, the semantics should
  say so (label change or `enabled: false`), or the user taps a dead button with no feedback.

### 5. Overlays, sheets, dialogs, and floating controls

- Persistent floating controls (mini players, floating CTAs, badges) are the highest-risk
  widgets in the app: sighted users can always see them, and it is tempting to wrap the whole
  thing in `ExcludeSemantics` "to reduce noise." That makes a permanent control permanently
  unreachable. Never blanket-exclude an interactive overlay — give it one clean labeled node
  with actions instead.
- Modal overlays should use `BlockSemantics` (or a route that scopes semantics) so background
  content is removed from the tree while the modal is up; otherwise users swipe into content
  they can't see or activate.
- Custom animated sheets can strand screen reader focus while animating in. When
  `MediaQuery.accessibleNavigationOf(context)` is true, consider presenting sheets instantly
  (zero duration) and requiring explicit dismissal.
- SnackBars are live regions by default; verify that error and cancellation snackbars actually
  carry meaningful text, since they may be the only feedback a user gets.
- Stacked CTAs (two floating buttons, overlapping tap targets) confuse spatial exploration —
  check what touch-exploration lands on.

### 6. Scrolling, lists, and pagination

- Set `semanticChildCount` on paginated scroll views so "item N of M" reflects loaded content.
- Infinite scroll: the "loading more" indicator at the bottom of the list is frequently
  excluded or unlabeled, so pagination is silent — the list just "ends" and then mysteriously
  grows. Give it a live-region label ("Loading more…").
- Auto-scrolling (jumping to the newest item, snapping to a playing element) can fight the
  screen reader's own focus and scroll position. Flag any programmatic `jumpTo`/`animateTo`
  that runs on build or on focus-relevant events for manual testing.
- Empty states need a label; a screen that is visually "empty with an illustration" should not
  be *silent*.

### 7. Custom accessibility actions

`CustomSemanticsAction` surfaces entries in the VoiceOver rotor ("Actions") and TalkBack's
actions menu. Look for opportunities where they collapse many swipes into one gesture:

- Secondary actions on list items: delete, share, open detail, mark read — instead of separate
  buttons cluttering every card.
- Global controls: a media app can expose play/pause/skip on an always-present (even 1px)
  semantics node so playback is controllable from any screen.
- Replacing gesture-only interactions: anything that requires long-press, drag, or a precise
  slider must have an action-based equivalent (e.g. "skip forward 10 seconds" instead of
  scrubbing).

Flag these as opportunities; do not add them automatically — which actions belong in the rotor
is a product decision.

### 8. Announcements

- Completed actions with no visible-only confirmation: request sent, item saved, joined,
  bookmark added, copied. If the only feedback is a color change or a subtle UI update, the
  screen reader user is left wondering whether the tap worked.
- Interruptions and background events: recording stopped by a phone call, playback ended,
  upload finished.
- Prefer state exposed on the widget (`Semantics`, live regions) over fire-and-forget
  announcements when the state persists; use `SemanticsService.announce(message,
  textDirection)` for transient events. Don't over-announce — a chatty app is as unusable as a
  silent one, which is why announcement wording is always HUMAN-REVIEW.

### 9. Low vision: dark mode, contrast, text scaling

- Both theme brightnesses should be first-class: check for hardcoded colors that only work in
  one mode, and contrast of text on brand/user-generated colors (compute luminance, pick
  black/white text accordingly).
- **Never lock text scaling** (`MediaQuery(textScaler: TextScaler.linear(1.0))`) app-wide
  without flagging it loudly in the report. It protects fragile layouts at the cost of every
  low-vision user's primary tool. If found, report it as Critical with the honest trade-off.
- Check handling of `MediaQuery.boldTextOf`, `highContrast`, and `disableAnimations` — most
  apps handle none of them; note it as an improvement, not a failure.
- Test-plan every screen at the largest accessibility text sizes: truncation, overflow, and
  tap targets that collapse.

## Patterns that work

Field-tested patterns from a production audio app used daily by blind users. Names are generic
— adapt them to the codebase's own conventions (and put label strings through the project's
localization system, never hardcoded, if the project is localized).

### Button labels that track state

The icon changes with state; the spoken label must change with the same state.

```dart
IconButton(
  tooltip: isPlaying
      ? l10n.pauseLabel
      : (isFinished ? l10n.replayLabel : l10n.playLabel),
  icon: Icon(isPlaying ? Icons.pause : Icons.play_arrow),
  onPressed: _togglePlayback,
)
```

### One card, one swipe

Collapse a composite card into a single labeled node, and move secondary actions into the
rotor/actions menu instead of extra buttons.

```dart
Semantics(
  container: true,
  button: true,
  label: '$title, by $author, $spokenDuration, $relativeDate',
  hint: 'Opens the episode',
  onTap: _openDetail,
  customSemanticsActions: {
    CustomSemanticsAction(label: 'Play'): _play,
    CustomSemanticsAction(label: 'Go to show'): _openShow,
    if (isOwner) CustomSemanticsAction(label: 'Delete'): _confirmDelete,
  },
  child: ExcludeSemantics(child: _CardVisuals(...)),
)
```

Remember the exclusion trap: everything a user needs from `_CardVisuals` (unread state,
progress, badges) must be re-stated in the label.

### Global controls that follow the user

A media app can render a tiny, visually invisible semantics node in every app bar exposing
transport controls as custom actions — screen reader users get play/pause/skip from any screen,
with an `onTap` that opens the full player. Sighted users never see it; blind users are never
stranded.

### Loading states that speak

```dart
Semantics(
  container: true,
  liveRegion: true,
  label: 'Loading conversations',
  child: ExcludeSemantics(child: ShimmerPlaceholder()),
)
```

Wrap this once as a reusable widget (e.g. `AccessibleLoadingState`) and use it for every
spinner, shimmer, and "saving…" state in the app.

### Sometimes the accessible version is a different widget

Transformed geometry (rotated sliders, custom-painted controls) can produce a broken semantics
tree. Don't fight it — branch:

```dart
final screenReaderOn = MediaQuery.accessibleNavigationOf(context);
return screenReaderOn
    ? ExcludeSemantics(child: StaticProgressIndicator(progress))
    // paired with 'Back 10 seconds' / 'Forward 10 seconds' custom actions
    : DraggableSeekBar(controller);
```

A precise drag gesture is near-unusable under a screen reader anyway; discrete actions are the
better experience, not a fallback.

### Write labels for the ear, not the eye

- Durations: speak "2 minutes 5 seconds", not "2:05" (which TTS may read as "two oh five").
  Always include a unit — a bare "0" is silence.
- Lead with what matters: "Selected, Morning run, 3 minutes" beats hearing "Selected" last.
- Counts need context: "5" is noise; "5 replies" is information. If a stats row of icons and
  bare numbers only makes sense visually, build the spoken sentence *into the component* — a
  component that is only accessible when every caller remembers to wrap it will eventually be
  called unwrapped.

### Announce what just happened

```dart
await _sendFollowRequest();
SemanticsService.announce(l10n.followRequestSent, Directionality.of(context));
```

Also announce when an action *couldn't* happen ("Player controls unavailable") — silence after
a rotor action is indistinguishable from a bug.

## Audit report format

ALWAYS use this exact structure:

```markdown
# Accessibility audit — <app or screen> — <date>

## Summary
2–4 sentences: overall state, what the codebase already does well, the biggest risks for
screen reader users. Then counts: X critical / Y should-fix / Z nice-to-have.

## Critical issues
Interactive elements that are unreachable, unlabeled, or unusable with a screen reader.

## Should fix
Reachable but confusing: fragmented cards, invisible state, silent state changes,
focus-order problems, locked text scaling.

## Nice improvements
Polish: better label wording, custom-action opportunities, grouping refinements,
unhandled low-vision flags.

## Safe automatic fixes
The subset of issues above this skill may patch under the Safe Fix Policy.

## Manual testing required
What only a human with a screen reader can judge: modal focus behavior, scroll-and-focus
interactions, announcement timing and wording, overall flow comprehension.

## Suggested VoiceOver test script
A numbered, screen-specific walkthrough built from the Manual Test Plan template.
```

Every issue entry uses this shape:

```markdown
- **File:** `lib/features/player/mini_player.dart`
  **Component:** Mini player overlay
  **Problem:** Entire overlay is wrapped in `ExcludeSemantics`; its play and stop buttons
  are invisible to screen readers.
  **Why it matters:** Sighted users can always see and tap the mini player; a VoiceOver user
  cannot reach playback controls at all once they leave the player screen.
  **Suggested fix:** Replace the blanket exclusion with one labeled `Semantics` node that
  exposes play/stop as custom actions and opens the full player on tap.
  **Disposition:** HUMAN-REVIEW — restructuring an overlay changes navigation flow.
```

`Disposition` is always `SAFE-AUTO-FIX` or `HUMAN-REVIEW`, with a one-clause reason.

## Safe Fix Policy

Be conservative. A wrong label is worse than a missing one — it actively lies to the user, and
no test suite will catch it.

**May fix automatically** (only when intent is unambiguous from surrounding code):

- Add a `tooltip`/label to an icon button whose purpose is obvious (`Icons.settings` on an
  `onPressed` that opens settings).
- Exclude clearly decorative images/icons from semantics.
- Add `button: true` (or equivalent role) to an obviously tappable control that already has a
  label.
- Improve an existing label where the handler makes the action certain (e.g. label says
  "Close" but the handler submits a form → fix to "Submit").

**Flag, never auto-fix** (requires product judgment):

- Changing navigation flow or focus order.
- Grouping or ungrouping composite UI (`MergeSemantics`, semantic containers, exclusions).
- Adding custom accessibility actions.
- Deciding what, when, or whether to announce state changes.
- Any user-facing copy or wording changes beyond the unambiguous-label case above.
- Restructuring lists, slivers, modals, overlays, or media/recording flows.

**Rules for every fix:**

- If the project localizes strings, add new labels through its localization workflow — a
  hardcoded English label in a localized app is itself a defect.
- Keep diffs minimal; never refactor while fixing.
- List every change made, and re-emit unfixed issues so nothing silently disappears.
- Never describe the result as "now accessible" — say what was fixed and what still needs
  human eyes and ears.

## Manual VoiceOver test plan

Emit this template filled in with the screen's real elements when asked for a test plan.

```markdown
# VoiceOver test plan — <screen or flow>

## Setup
1. Enable VoiceOver: Settings → Accessibility → VoiceOver. Better: enable the Accessibility
   Shortcut (triple-click side button) so you can toggle it fast.
2. Basics: swipe right/left = next/previous element; double-tap = activate; two-finger
   scrub (Z shape) = back; twist two fingers (rotor) → "Actions" for custom actions.
3. Honesty mode: turn on Screen Curtain (triple-tap with three fingers) so you cannot cheat
   by looking. This is the single most instructive thing you will do.

## Walkthrough
1. Open the screen. What is the FIRST thing VoiceOver reads? Is it what matters most?
2. Navigate by swiping only — no touch exploration. For every element, verify:
   - **Name**: says what it is, in words a person would use.
   - **Role**: announced as button/header/adjustable where appropriate.
   - **State**: selected / playing / disabled / expanded is spoken, not just shown.
3. Can you reach and activate every primary action for this screen? Count the swipes it
   takes to reach the most important one.
4. Does focus order match the logical reading order of the screen?
5. Trigger each state change: loading, error, success, <recording started/stopped>,
   <playback started/paused>, navigation. Is each one perceivable without sight?
6. Open every sheet/dialog/overlay this screen can show. Does focus move into it? Can you
   get out? Can you still hear background content that should be blocked?
7. Repeat the core path with the largest accessibility text size and in dark mode.

## Log
Write down every moment you were stuck, surprised, or unsure what just happened —
verbatim, while it's fresh. Each one is a bug, even if the code is "correct."

## Then
Hand the app to a real screen reader user. This plan finds mechanical problems;
they will find the experience problems.
```

For Android, run the same plan with TalkBack (swipe gestures are similar; the rotor's
equivalent is the reading controls / actions menu).

## Why this matters

This skill supports one core idea: **accessibility is not adding semantic labels.** Labels are
the beginning. Real accessibility means the app is understandable and usable when it is
experienced as audio, focus order, state, and actions instead of sight. A screen can have a
label on every widget and still be a maze; a screen with fewer, better-grouped nodes, honest
state, and one well-chosen custom action can feel effortless. Small fixes here have outsized
impact — and nearly all of them make the app better for everyone else too.
