# The Lucky Branding Workflow — five phases

A five-phase brand-identity process with an iterative feedback loop at each stage. The output
of phase N is the input of phase N+1 — no skipping ahead. Phase 5 produces machine-readable
artifacts that a website, app, or email system consumes directly.

The discipline matters more than any single deliverable: a brand built out of order (tokens
first, creative direction never) has no audit trail for *why* it looks the way it does, and
can't be reproduced or defended. The phases exist to force the thinking before the making.

---

## Phase 1 — Creative Direction

**Purpose:** Get visually aligned with the client before a single mark is drawn. Surfaces goals,
audience, tone, and two aesthetic directions for feedback.

**Input:** Project brief
**Output:** `creative-direction-0.x.md` (or PDF for the client), iterated until approved
**Typical iterations:** 0.1 → feedback → 0.2 → approved

**Document structure:**
1. Cover + quick intro (why this step matters, how to read the doc)
2. **Concept** — one-paragraph brand positioning statement (a positioning statement, not a tagline)
3. **Your Audience** — who they are, what matters to them, what draws them to the brand
   (paragraph + a 3-row table: What matters to them / What they're looking for / What draws them)
4. **Your Tone** — 4 keyword pairs, each with a one-line explanation
   (e.g. "Transparent & Direct — say what the product does, what it costs, what it doesn't do")
5. **Your Aesthetic No.01** — first visual direction across three axes: Logo & Graphics /
   Colour & Texture / Font & Voice
6. **Your Aesthetic No.02** — alternate direction, distinctly different across the same three axes
7. **What's needed to proceed** — table of open unknowns marked ❓
8. **Next Steps** — exactly 4 feedback questions:
   - Does the brand vision / audience / tone wording feel right?
   - Which inspiration images connect most? Will the audience connect?
   - Any images that don't align?
   - Ready to move forward or continue refining?

**Two aesthetics — not four, not one.** Two genuinely build-able alternatives, not "the chosen
one" plus a strawman. A strawman makes Phase 1 ceremonial; four directions can't be seriously
evaluated in one pass and signal that the upstream narrowing wasn't done.

**Iteration trigger:** Client answers the questions → adjust concept, tone, or aesthetic →
increment the version (keep 0.1; don't overwrite — the version trail is the record).

**Approval gate:** client picks ONE aesthetic and answers the 4 questions. Only then → Phase 2.

---

## Phase 2 — Logo Concept

**Purpose:** Generate logo options from the approved brief and iterate until one concept is approved.

**Input:** Approved Creative Direction + `logo-concept-0.1.md` brief
**Output:** Generated SVG/PNG logo options → `logo-concept-0.x.md` with embedded visuals
**Typical iterations:** 0.1 (3 options) → pick direction → 0.2 (refined) → approved
**Deliverable per option:** primary horizontal lock-up + secondary stacked lock-up + mini-mark,
each in 3 colour variants (brand-on-surface, ink-on-surface, surface-on-brand)

### Pick the right tool for the logo type

The brief itself dictates the right tool. Don't default to one.

**Tool A — SVG rendered in your code editor** (preferred for typographic / editorial /
minimal-geometric marks)
- Use when: the logo is a typographic wordmark, a custom letterform monogram, a simple
  geometric mark (a quote glyph, a paragraph mark, a leaf shape) — anything where the value is
  in PRECISION, not illustration.
- Why: typography rendered with the actual web font in SVG is exact. Raster image-gen
  approximates letterforms badly at small sizes. SVG paths are production-ready — the final
  format, not a step that needs vectorising later.
- How: write SVGs that load the font via `<defs><style>@import url(google-fonts);</style></defs>`,
  one `.svg` per lock-up per colour variant. Provide an inspection HTML that loads them all at
  once for the review pass.

**Tool B — an AI image generator** (for illustrative / textured / hand-drawn marks)
- Use when: the logo is illustrative (animals, characters, hand-drawn shapes), textured/painterly,
  or anything a human designer would normally sketch before vectorising.
- Why: image-gen is the right tool for illustrative concepts where typography isn't the carrier
  of the brand idea. The output is raster; the chosen direction is then vectorised by hand in
  Illustrator / Inkscape.

**Decision rule (write it in the Phase 2 brief, section "Render tool"):**
- Reading the chosen Aesthetic in Phase 1 — does it describe a logo of letterforms / geometric
  glyphs / typographic confidence? → **Tool A** (SVG).
- Does it describe illustration / texture / something a designer would sketch before
  vectorising? → **Tool B** (image-gen).

**Hand-coded SVG IS a deliverable when** the logo is typographic. It IS NOT a substitute for
image-gen when the logo is illustrative — there, raise the blocker rather than producing stiff,
wrong output.

**Output document structure:**
1. **Refined Concept** — primary logo display (generated)
2. **Primary Logo** — horizontal lock-up
3. **Secondary Logo** — stacked lock-up
4. **Mini-Mark** — mark only
5. **Sub-Marks** — monogram or icon element
6. **Deeper Meaning** — written rationale (from the brief)
7. **Colour Palette** — applied to the logo display
8. **Next Steps** — feedback questions:
   - What do you like/dislike about the mark and palette?
   - Ready to move forward or keep refining?

**Approval gate:** client says "this is the logo." Only then → Phase 3.

---

## Phase 3 — Brand Guidelines

**Purpose:** Complete, final style guide that gives the client confidence to make design
decisions independently after delivery.

**Input:** Approved Logo Concept + finalized palette
**Output:** `brand-guidelines.pdf` (final, no version number — this is the deliverable)

**Document structure:**
1. **Creative Direction summary** — brand heart, your people, your vibe (condensed from Phase 1)
2. **Brand Elements** — primary logo, secondary logo, mini-mark/icon, sub-marks (each with usage
   rules + clear-space guidelines). Optional: a contextual mockup.
3. **Color Palette** — 5 colors with visual display (01–05 numbered), role description for each
4. **Color Codes** — full technical specs: HEX, RGB, CMYK, Pantone for each color + a guide on
   when to use each code type
5. **Typography** — 3 fonts, 3 roles (tagline / headlines+quotes / body copy) with usage rules
6. **Patterns** (if applicable) — brand pattern system
7. **Final Files Setup** — preview of how the deliverables are organized (folder structure)
8. **Next Steps** — 2 approval questions:
   - Happy with everything? Any gaps?
   - Ready to approve and receive final files?

**Color system — always 5 colors:** primary dominant, secondary contrast, 2 complementary/
backgrounds, 1 muted black for text. If the brand doesn't obviously "need" 5, define the missing
slots anyway (neutrals, semantic, muted dark) — print-readiness depends on them existing.

**Typography system — always 3 fonts:** one for taglines/subheadlines, one for headlines/quotes,
one for body copy. All on Google Fonts unless a licensed font is specifically required.

**5 colors. 3 fonts. Not 4 colors, not 2 fonts. These are the canonical counts.** And the color
codes must be HEX + RGB + CMYK + Pantone — not just HEX. That is what makes the guideline
print-ready (look up CMYK + Pantone equivalents via a search-by-HEX color finder).

---

## Phase 4 — Brand Package Delivery

**Purpose:** Hand over all production-ready files, organized for immediate use.

**Input:** Approved Brand Guidelines
**Output:** `[Brand Name] - Brand Package/` folder with 4 subfolders

**Folder structure:**
```
01-[Brand]-Logos/
    CMYK/                          ← EPS files, print use
    RGB/
        Transparent Background/    ← PNG files, web use
        Solid Background/          ← PNG files, web with bg
    Editable Logos/                ← AI source file
02-[Brand]-Brand-Guidelines/
    [Brand]-Brand-Guidelines.pdf
03-[Brand]-Mockups/                ← Contextual brand mockup images
04-[Brand]-Fonts/
    [Font1]/                       ← OTF or TTF files
    [Font2]/
```

### Token-tier handoff gate

No package ships until its `tokens.json` passes the gate in `tokens/phase4-handoff-gate.md`.
Flat hex with no semantic layer forces whoever builds with the brand to make brand decisions
that aren't theirs to make. The gate guarantees the brand is consumable mechanically. Token
architecture: `tokens/schema.md`. Starter: `tokens/_template/`. Build: `tokens/sd.config.mjs`.

---

## Phase 5 — Text Artifact Extraction

**Purpose:** Make the brand machine-readable so code can implement it directly without parsing PDFs.

**Input:** Brand Package (Phase 4)
**Output:** `guidelines.md` + `voice.md` in `brands/<name>/`

**`guidelines.md` contains:**
- Brand heart (mission)
- Audience description
- Color palette — HEX, RGB, CMYK, Pantone, usage rules (the full set from Phase 3, not just HEX —
  this file is the system of record even if implementation only uses HEX)
- Typography — font names, roles, specific formatting rules
- Logo system — mark types, use cases, file locations
- Web implementation (Tailwind config, CSS variables, Google Fonts import)
- Concept evolution log

**`voice.md` contains:**
- 4 voice attributes with one-line descriptions
- 5 writing dos
- 5 writing don'ts
- Tagline
- 5 on-brand headline examples
- 5 off-brand examples with explanation
- Copy samples (social, about, CTA)

**Phase 5 is LAST, not first.** Producing `guidelines.md` or Tailwind tokens before an approved
Phase 1 is the single most common failure — it works in code but has no audit trail. If you catch
yourself doing it, stop and produce the missing phases retroactively. The audit trail IS the brand.

---

## Per-brand checklist

- [ ] Phase 1: Creative Direction approved (`creative-direction-0.x.md`)
- [ ] Phase 2: Logo Concept approved (`logo-concept-0.x.md`)
- [ ] Phase 3: Brand Guidelines finalized (`brand-guidelines.pdf`)
- [ ] Phase 4: Brand Package delivered (4-folder structure) + tokens pass the handoff gate
- [ ] Phase 5: `guidelines.md` + `voice.md` extracted
- [ ] Brand `CONTEXT.md` updated with the complete package map
- [ ] Status set to ✅ Complete
