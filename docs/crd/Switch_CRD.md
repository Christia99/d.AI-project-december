---
id: switch
name: Switch
version: 0.4.1
format: 2
lifecycle: active
tier: core
composition: basic
category: forms
status:
  requirements: complete
  design_specs: complete
  implementation: in_progress
  docs_guidance: complete
figma: https://www.figma.com/design/uLgeOTM7sj67wDOddePghU/?node-id=2010-505
docs_site:
related_crds:
  dependency: []
  precedent: [radio]
last_updated: 2026-12-08
---

# CRD: Switch

---

# 1 · Requirements

## Purpose

Turns one setting on or off, and the change applies straight away, with no Save button.

## Scope

**In scope:**

- One switch, with or without a visible label
- Settings lists
- Table rows and card headers, where the row or card names the setting

**Out of scope:**

- An option submitted later with a form: Checkbox
- One choice from a set: Radio
- Telling the person a save failed: Toast
- A description under the label: Field

## Anatomy

- **Track**: the pill-shaped body that shows the value
- **Thumb**: the circle inside the track that sits at one end for off and the other for on
- **Label**: the text before the track. Optional

## Functional requirements

* F1: A switch holds one of two values: off or on.
* F2: Activating an off switch turns it on.
* F3: Activating an on switch turns it off.
* F4: The value changes on activation, without waiting for the consumer to confirm it.
* F5: The label sits before the track.
* F6: The label takes the width the track doesn't use, so the track sits at the end of the
  switch.
* F7: A long label wraps. It never truncates.
* F8: When the label wraps, the track aligns with its first line.
* F9: The person can't change a disabled switch's value.

## States

* S1: Every state exists for each value: off and on.
* S2: Default: at rest.
* S3: Hover: the pointer is over the track, the label or the gap between them.
* S4: Pressed: the pointer is held down on the track, the label or the gap between them.
* S5: Focus: the switch has keyboard focus.
* S6: Disabled (F9).

## Behaviour

* B1: Clicking the track, the label or the gap between them toggles the value.
* B2: On a value change, the thumb slides to the other end of the track, and the track's colour
  changes with it.
* B3: Under reduced motion, a value change jumps straight to the end state.

## Content

## Accessibility

* A1: The switch has `role="switch"`, with `aria-checked="true"` when on and `"false"` when
  off, so it's announced as on or off.
* A2: The track and thumb are decorative and hidden from assistive technology.

## Integration

**Composition rules:**

**Children:** none.

**Used in:** settings lists, table rows, card headers

## Ruled out

- A mixed value: a setting is either on or off. A partly-selected parent is Checkbox's job.
- The label after the track: reading the setting before the switch is the settings-list
  pattern, and it keeps Switch and Checkbox apart.
- Label side as a property: doubles the variants and invites both on one screen.
- The track right beside the label: tracks zig-zag down a list.
- On/Off text beside the track: the thumb's position already shows the state without colour,
  and it adds strings to translate.
- An icon in the thumb: the thumb's position is already enough; an amendment can add it.
- A second size: web only, and no evidenced need yet.
- An error state: the change applies at once, so there's no submit to fail.
- A pending or saving state: the consumer owns saving (F4).
- Read-only: native inputs ignore `readonly`. Show the value as text instead.
- A track-only, or track-and-label, click target: a smaller target, or a dead gap in the middle
  of the row.
- Enter toggling the switch: Space is the native control's key, and Enter stays free to submit
  a form.
- Truncating the label: it would hide what the setting does.
- The track centred on a wrapped label: it drifts away from the words it controls.
- Fading under reduced motion: a jump matches Checkbox and needs nothing extra designed.
- State marks in the track (the concept's I and O): the thumb's position already shows the
  state, and white marks on a light track fail contrast.
- The concept's pressed-in track, gradient thumb edge and grey-on-grey fills: no tokens exist for
  them, and they fail non-text contrast.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

## Notes

Precedent: the [Checkbox CRD](https://github.com/masofon/pluto-ds/blob/main/docs/crd/Checkbox_CRD.md),
in the starter's example repo.

Figma's motion frames crossfade the off and on variants, because the Figma API can't animate a
layer inside an instance. B2's slide is built in code.

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| value | Variant | off | off, on | |
| state | Variant | default | default, hover, pressed, focus, disabled | Only disabled is a code prop; the rest are interaction states |
| Show label | Boolean | true | | |
| Label | Text | Switch label | | |

## Design decisions

* 2026-12-04: The label is optional (Anatomy), so a switch can sit in a table row or card
  header that names the setting. Follows Checkbox.
* 2026-12-04: B1 makes the whole row the target, like Checkbox's, accepting that a stray click
  changes a setting.
* 2026-12-04: F4, so it feels fast; saving and failure belong to the consumer (atom versus
  consumer).
* 2026-12-04: The designer delegated the calls below to Claude's recommendations.
* 2026-12-04: A description under the label belongs to Field, so Switch stays a single control,
  like Checkbox.
* 2026-12-04: Colours come from the control set shared with Checkbox, so the two read as one
  family. The off track takes Checkbox's unchecked colours.
* 2026-12-04: The off thumb gets new Component-tier tokens in the control set: controls carry
  too many states for Semantic (token conventions § Which tier, step 2).
* 2026-12-04: The thumb keeps the concept's raised look, through the system's small elevation,
  and its size relative to the track.
* 2026-12-04: Off-scale concept sizes snap to the nearest scale step, as Checkbox's did.

---

# 3 · Implementation

## Implementation decisions

* 2026-12-04: A native checkbox input with `role="switch"`, inside a `label`: the browser gives
  B1's whole-row target, Space to toggle and the announced state, with no JavaScript.
* 2026-12-04: Plain HTML and CSS, no framework: the repo has no app or build tooling yet.
* 2026-12-04: Motion timing and easing come from the Figma motion frames' keyframes; the thumb
  slides per B2, though Figma shows a crossfade (Notes).

## Dev notes & deviations

* A1: the switch sets `role="switch"` but no `aria-checked` attribute. The native checked state
  is exposed as on or off instead, and ARIA in HTML forbids `aria-checked` on a checkbox input.
  Flagged to the designer: A1's wording needs updating.
* S3–S5 (hover, pressed, focus) can't be triggered in an automated test page: checked by eye.

---

# 4 · Documentation guidance

## Usage

**When to use:**

- A setting that applies straight away, with no Save button
- Turning a feature or preference on or off in a settings list, a table row or a card header

**When not to use:**

- The choice is submitted later with a form: use Checkbox
- Only one option from a set: use Radio
- The person can see the setting but never change it: show the value as text

**Patterns:**

- Settings list: stack switches at the full width of their container, so the tracks line up
  at the end (F6).
- A setting that depends on another: disable it while the other is off (F9).
- Table row or card header: turn the label off, and let the row name the setting.

**Content:**

- Name the setting, not the action: "Email notifications", not "Turn on email notifications".
  The switch already shows on or off.

## Gotchas

- If saving fails, switch it back and say so in a Toast. The switch never reverts itself (F4),
  so it would show a value that wasn't saved.
- A switch without a visible label still needs an accessible name. Without one, a screen
  reader announces only "switch, off".
