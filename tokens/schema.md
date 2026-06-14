# Token Architecture Spec

The constitutional rules for every brand's `tokens.json`. This file exists so that no handoff
to an implementer ever ships raw hex with no semantic layer again. Tokens travel as structured
data, named for **use**, not for **appearance**. The token name does the work the handoff doc
used to do.

Spec basis: W3C Design Token Community Group (DTCG) format, compiled with Style Dictionary v4.
Authoring color space is **OKLCH** (perceptually uniform); every color token carries a hex
fallback for legacy targets.

---

## The three tiers

Tokens flow downhill only. A tier may reference the tier directly above it. Never sideways,
never up.

```
PRIMITIVE  (raw, brand-agnostic value)         color-green-500 = oklch(62% 0.12 150)
   │  referenced by
   ▼
SEMANTIC   (intent / role, brand decision)      color-action-primary = {color-green-500}
   │  referenced by
   ▼
COMPONENT  (one specific component slot)         button-bg-default = {color-action-primary}
```

### Tier 1 — Primitive
- Raw values only. The full palette ramp, the spacing scale, the radius scale, the font stack.
- Named by hue + numeric step (`color-green-500`), never by intent.
- A component MUST NOT reference a primitive directly. UI never says `green-500`; it says
  `action-primary`. Primitives are the only tier allowed to hold a literal value.
- Lives under the `primitive` key in `tokens.json`.

### Tier 2 — Semantic
- Encodes a brand decision: surface, text, action, feedback, border.
- Value is always a `{reference}` to a primitive — never a literal.
- This is the layer the implementer reads. `color-action-primary`, `color-surface-subtle`,
  `color-feedback-success`, `color-text-on-brand`.
- Lives under the `semantic` key.

### Tier 3 — Component
- Maps one component slot to a semantic token. `button-bg-default → {color-action-primary}`.
- Optional per brand; only authored when a component needs a slot that semantics don't name
  cleanly (e.g. `card-shadow-color`, `input-border-focus`).
- Value is always a `{reference}` to a semantic token — never a primitive, never a literal.
- Lives under the `component` key.

---

## Naming rules

- **Kebab-case, dot-namespaced in JSON, dash-flattened in CSS.** JSON path
  `color.action.primary` → CSS var `--color-action-primary`.
- **Pattern:** `<category>-<role>-<variant?>-<state?>`.
  - category: `color | space | size | radius | font | shadow | motion`
  - role (semantic): `surface | text | action | feedback | border | brand`
  - variant: `primary | secondary | subtle | emphasis | inverse | success | warning | danger | info`
  - state: `default | hover | active | disabled | focus`
- **No appearance words in semantic/component tiers.** Banned at tier 2+: `green`, `gold`,
  `400`, `light`, `dark-blue`. If a reviewer can read the swatch from the name, it's a primitive.
- **No magic numbers in component tier.** A literal in `component` is a spec violation — it
  means a semantic token is missing. Add the semantic token instead.
- Every token is a DTCG object: `{ "$value": ..., "$type": "color", "$description": "..." }`.
  `$description` is required on every semantic token (it's the usage contract).

---

## Dark-mode derivation rules

Dark mode is **not** a lightness flip of the hex. It is a re-mapping at the **semantic** tier:
primitives stay constant, semantic aliases point at different primitive steps.

1. **Primitives never change between modes.** `color-green-500` is the same OKLCH value in
   light and dark. You do not invent a `green-500-dark`.
2. **Semantics re-point per mode.** In light, `color-surface-default → color-neutral-50`. In
   dark, `color-surface-default → color-neutral-950`. The token name the implementer consumes
   is identical; only the reference moves.
3. **Lightness inverts on the L axis, hue + chroma are preserved.** When picking the dark
   counterpart step, hold OKLCH H and C; choose the step whose L mirrors the light step about
   ~L 50%. `oklch(96% 0.02 145)` (light surface) → `oklch(18% 0.02 145)` (dark surface) —
   same hue family, perceptually paired.
4. **Chroma compensation in dark.** Pure-bright accents bloom on OLED. For `action`/`feedback`
   accents in dark mode, drop chroma ~10–15% and raise L slightly relative to the naive mirror.
   Encode this as a deliberately chosen darker-mode primitive step, not an ad-hoc CSS patch.
5. **Contrast target is APCA, not WCAG 4.5:1.** Validate text-on-surface pairings to Lc ≥ 60
   for body, Lc ≥ 75 for small/thin text — closer to how brand-weight type actually reads.
6. **Modes are expressed as Style Dictionary modes / DTCG `$extensions` mode groups**, so one
   `tokens.json` emits `:root` (light) and `[data-theme="dark"]` (dark) from a single source.

---

## Composite + multi-brand

- Composite tokens (`shadow`, `typography`, `border`, `transition`) use DTCG composite `$type`
  with sub-values that themselves `{reference}` primitives.
- A shared `_template/` primitive layer (neutral grays, motion curves, radius, spacing) is the
  inheritance root. A brand folder overrides only the brand-specific primitives + its semantic
  mapping. This is the multi-brand `compose` pattern: one core, N brand overrides, zero
  primitive duplication.

---

## Handoff is machine-readable

The deliverable is the `tokens.json` plus the Style Dictionary build output (CSS custom
properties + Tailwind theme extension + Figma Variables JSON). The PDF/Figma frame is a view
of the tokens, never the source. If the implementer has to interpret, the spec failed. See
`phase4-handoff-gate.md` for the gate that enforces this before any package ships.
