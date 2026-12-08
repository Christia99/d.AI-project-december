---
id: radio-group
name: Radio group
version: 0.1.1
format: 2
lifecycle: active
tier: core
composition: composite
category: forms
status:
  requirements: in_progress
  design_specs: in_progress
  implementation: not_started
  docs_guidance: in_progress
figma: https://www.figma.com/design/uLgeOTM7sj67wDOddePghU/?node-id=2027-206
docs_site:
related_crds:
  dependency: [radio]
  precedent: []
last_updated: 2026-12-08
---

# CRD: Radio group

---

# 1 · Requirements

## Purpose

Asks one question in a form and collects one answer from a small set of options.

## Scope

**In scope:**

- The group label, description, options and error message
- Keeping one option selected at most
- Marking an optional group
- Disabling the whole group

**Out of scope:**

- Each option's look, states and click target: Radio
- Any number of answers from a set: Checkbox
- A setting that applies straight away: Switch
- A long list of options: Select

## Anatomy

- **Group label**: names the question the options answer
- **Description**: optional help text for the whole group
- **Options**: the group's radios, each a Radio
- **Error message**: an error icon and text, shown only when the group has an error

## Functional requirements

* F1: A group holds two or more options.
* F2: At most one option in a group is selected.
* F3: A group may start with no option selected.
* F4: Every group has a visible group label.
* F5: The description is optional. When shown, it sits between the group label and the options.
* F6: The options stack, one per line.
* F7: A group comes in two sizes: default and large.
* F8: An optional group marks its group label as optional (C1).
* F9: The error message sits below the options.
* F10: The error message shows an error icon as well as its text.

## States

* S1: Default: no error message.
* S2: Error: the error message shows.
* S3: Disabled: every option is disabled, and the group label and description take the disabled
  colours.

## Behaviour

* B1: Selecting an option deselects the option selected before it.

## Content

* C1: An optional group shows "(optional)" after the group label's text.

## Accessibility

* A1: The group label is the group's accessible name.
* A2: The description and error message are read with the group label when focus enters the
  group. The error message isn't announced the moment it appears.

## Integration

**Composition rules:**

* I1: Every option takes the group's size (F7).
* I2: Disabling the group disables every option (S3).

**Children:** Radio

**Used in:** forms

## Ruled out

- Leaving the description, error message and optional marker to a Field component: the system
  has no Field, and a group needs its own group label.
- Options side by side: long labels wrap awkwardly. Add it if a screen needs it.
- Each option setting its own size: a group could mix sizes.
- An asterisk on required groups: it needs explaining, and screen readers read it poorly.
- No required or optional marker: people couldn't tell before submitting.
- The error message above the options: it pushes the options down when it appears.
- A coloured bar beside a group with an error: an extra part and token, with no evidenced need.
- Always one option selected: it forces a default where none is fair.
- Announcing the error message as it appears: noisy when several groups show errors at once.
- A fixed set of radios with a show property each: it caps the number of options.
- The warning icon for the error message: it also means caution, which isn't an error.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

## Notes

Hover, pressed and focus belong to each option: see the Radio CRD. In Figma the options sit in
a slot, which can't apply I1 or I2: designers set size and disabled on each Radio instance. Moving between options with
the arrow keys is a general keyboard convention, so it isn't restated here.

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| size | Variant | default | default, large | F7 |
| state | Variant | default | default, error, disabled | S1–S3 |
| Group label | Text | Group label | | The question |
| Optional | Boolean | false | | Adds "(optional)" (C1) |
| Show description | Boolean | true | | F5 |
| Description | Text | Description | | |
| Error message | Text | Error message | | Shown in the error state |
| Options | Slot | Three Radios | Radio | F1, F6 |

## Design decisions

* 2026-12-08: The group owns its description, error message and optional marker, unlike the
  example repo's Checkbox, which leaves them to a Field: this system has no Field yet.
* 2026-12-08: The designer delegated the design calls below to Claude's recommendations, with no
  concept sketch.
* 2026-12-08: The group label is weightier than the options' labels and grows with the size, so
  the question reads first.
* 2026-12-08: The error icon is the one described for errors, not the warning icon.
* 2026-12-08: The options are a slot of Radio instances, so a group can hold any number of them.
* 2026-12-08: No new tokens: the text colours and Radio's tokens cover every part.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

- Asking one question in a form, with a small set of answers that people should all see

**When not to use:**

- Several answers can be chosen: use Checkbox
- The choice applies straight away, with no submit: use Switch
- A long list of answers: use Select

**Patterns:**

**Content:**

## Gotchas
