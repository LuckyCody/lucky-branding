# Token-Tier Handoff Gate

No brand package ships to the implementer until its `tokens.json` passes this gate. This closes
the recurring failure where flat hex files with no semantic layer force the implementer to make
brand decisions that belong to the brand author. Token architecture spec: `schema.md`. Starter
source: `_template/tokens.json` + `_template/typography.json`. Build pipeline: `sd.config.mjs`.

**Gate checklist (all must pass):**

- [ ] **Semantic layer present.** Every brand decision is named for *use* (`color-action-primary`,
      `color-surface-subtle`, `color-feedback-success`) — not for appearance. No component or
      UI surface references a raw value or a primitive step name.
- [ ] **Primitives separated from semantics.** Raw palette / scale lives under `primitive`;
      intent aliases under `semantic`; component slots under `component`. References flow
      downhill only (component → semantic → primitive), never sideways, never up.
- [ ] **Dark-mode derivation defined.** Dark mode is a semantic re-mapping (`$extensions["mode.dark"]`),
      NOT a hex flip. Primitives are mode-invariant; semantics re-point per mode; OKLCH L
      mirrors about ~50% with hue/chroma preserved; accents get chroma compensation. Contrast
      validated APCA (Lc ≥ 60 body, ≥ 75 small text).
- [ ] **Machine-readable.** Source is DTCG `tokens.json` (OKLCH values + hex fallback). The
      Style Dictionary build (`node ... style-dictionary build --config ./sd.config.mjs`)
      succeeds and emits all three platforms: CSS custom properties, Tailwind theme extension,
      Figma Variables JSON. The PDF/Figma frame is a *view*, never the source.
- [ ] **Typography tokenized.** Type scale shipped as fluid `clamp()` expressions (not static px)
      plus variable-font axis → voice-register → CSS-variable mapping (`_template/typography.json`).
- [ ] **Zero interpretation debt.** If the implementer would have to ask "is this a surface or a
      border?" or "what's the hover state?" — the gate fails. Add the missing semantic/component
      token.

The gate is the contract between the brand author and whoever builds with the brand — a website,
an app, an email system. Passing it means the brand can be consumed mechanically, with no
back-and-forth about what a color "means."
