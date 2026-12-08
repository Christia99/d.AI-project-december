---
id: radio
name: Radio
version: 0.1.0
format: 2
lifecycle: requested
tier: core
composition: basic
category: forms
status:
  requirements: in_progress
  design_specs: not_started
  implementation: not_started
  docs_guidance: in_progress
figma:
docs_site:
related_crds:
  dependency: []
  precedent: [switch]
last_updated: 2026-12-08
---

# CRD: Radio

---

# 1 · Requirements

## Purpose

Picks one option from a small set, where seeing every option helps people decide.

## Scope

**In scope:**

- One radio and its label, in two sizes
- Radios inside a Radio group

**Out of scope:**

- The group's label, error and layout, and moving between options: Radio group
- Any number of options from a set: Checkbox
- A setting that applies straight away: Switch
- A long list of options: Select

## Anatomy

- **Circle**: the round control that holds the value
- **Indicator**: the dot inside the circle when selected; nothing when unselected
- **Label**: the text after the circle

## Functional requirements

* F1: A radio is either selected or unselected.
* F2: Activating an unselected radio selects it.
* F3: Activating a selected radio leaves it selected.
* F4: Every radio has a visible label.
* F5: The label sits after the circle.
* F6: A long label wraps. It never truncates.
* F7: When the label wraps, the circle aligns with its first line.
* F8: A radio comes in two sizes: default and large.
* F9: The person can't select a disabled radio.

## States

* S1: Every state exists for each value and size.
* S2: Default: at rest.
* S3: Hover: the pointer is over the circle, the label or the gap between them.
* S4: Pressed: the pointer is held down on the circle, the label or the gap between them.
* S5: Focus: the radio has keyboard focus.
* S6: Disabled (F9).

## Behaviour

* B1: Clicking the circle, the label or the gap between them selects the radio.
* B2: On selection, the indicator grows from the circle's centre and the circle takes the selected
  colours.
* B3: On losing selection, the indicator shrinks away and the circle returns to the unselected
  colours.
* B4: Under reduced motion, B2 and B3 jump straight to the end state.

## Content

## Accessibility

## Integration

**Composition rules:**

**Children:** none.

**Used in:** Radio group

## Ruled out

- Radio covering the whole group: it would become a composite, unlike Checkbox and Checkbox
  group.
- The label before the circle: that settings-list pattern is Switch's, and radios line up with
  checkboxes in a form.
- Unselecting by clicking a selected radio: native radios don't, and a "None" option does the job.
- An error state on the circle: Radio group shows the error.
- Read-only: native inputs ignore `readonly`. Show the value as text instead.
- A circle-only click target: a smaller target, and clicking the label would do nothing.
- Fading the indicator in: growing reads as filling the circle.
- Truncating the label: it would hide part of the option people choose between.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| Who writes the Radio group CRD, which Radio can't be used without (Notes)? | Designer | Before Radio's development starts | Open |

## Notes

Only one radio in a group is selected, and arrow keys move between them: both belong in the Radio
group CRD. Precedent: the
[Checkbox CRD](https://github.com/masofon/pluto-ds/blob/main/docs/crd/Checkbox_CRD.md), in the
starter's example repo.

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|

## Design decisions

* 2026-12-08: F4 overrules Checkbox and Switch, whose labels are optional: every option must be
  readable.
* 2026-12-08: F8 overrules Checkbox and Switch's single size: the large size is for prominent
  choices, such as a plan or a delivery option.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

- Choosing one option from a small set, when seeing every option helps people decide

**When not to use:**

- Any number of options can be chosen: use Checkbox
- The choice applies straight away, with no submit: use Switch
- A long list of options: use Select

**Patterns:**

- Use the large size for prominent choices, such as a plan or a delivery option.

**Content:**

## Gotchas
