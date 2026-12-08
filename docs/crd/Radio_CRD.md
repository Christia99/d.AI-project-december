---
id: radio
name: Radio
version: 0.3.0
format: 2
lifecycle: active
tier: core
composition: basic
category: forms
status:
  requirements: complete
  design_specs: complete
  implementation: not_started
  docs_guidance: complete
figma: https://www.figma.com/design/uLgeOTM7sj67wDOddePghU/?node-id=2022-359
docs_site:
related_crds:
  dependency: [radio-group]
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
- The success tokens for selected: they mean "it worked", and Radio would change with them.
- Violet hover on an unselected radio: it would flash violet, then turn green on click.
- A size token for the indicator: it needs an off-scale value, and padding scales with the circle.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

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
| size | Variant | default | default, large | F8 |
| value | Variant | unselected | unselected, selected | F1 |
| state | Variant | default | default, hover, pressed, focus, disabled | Only disabled is a code prop; the rest are interaction states |
| Label | Text | Radio label | | The label's text |

## Design decisions

* 2026-12-08: F4 overrules Checkbox and Switch, whose labels are optional: every option must be
  readable.
* 2026-12-08: F8 overrules Checkbox and Switch's single size: the large size is for prominent
  choices, such as a plan or a delivery option.
* 2026-12-08: The selected radio is a coloured ring with the indicator inside, following the
  designer's concept, rather than a filled circle like Checkbox's checked box.
* 2026-12-08: Selected is green, not the violet Checkbox and Switch use: the designer's brand
  colour for choices. Claude recommended violet, so the form controls read alike.
* 2026-12-08: New Component tokens, in the shared `control` set: `selected` for the ring and
  indicator in every state, and `unselected` hover and pressed, so hovering previews the
  selected colour. They alias the green ramp rather than the concept's exact green, which fails
  non-text contrast in Light.
* 2026-12-08: The indicator's size comes from padding inside the circle, not its own size token,
  so it scales with the size. It's a little larger than the concept's half-circle.
* 2026-12-08: The large size grows the circle and the label together.
* 2026-12-08: The designer writes the Radio group CRD next. Radio's development waits for it
  (Notes).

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
- Stack the options one per line, so the circles line up and the list is easy to scan.
- Show an option that can't be chosen right now as disabled, rather than hiding it, so the list
  doesn't shift and people know it exists (F9).

**Content:**

- Name the option, and keep the options parallel in shape: "Standard delivery", "Express
  delivery".
- Make the options exclusive, so every answer fits exactly one of them.
- When none of the options may apply, offer a "None" option. A selected radio can't be
  unselected (F3).

## Gotchas

- Figma doesn't stop two radios being selected. Set the value on each instance yourself.
- Set the radio's width, or make it fill its container. With hug, a long label can't wrap (F6).
