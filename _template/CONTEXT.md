# [Brand Name] — Brand Identity

> Copy this folder to `brands/<name>/` to start a new brand.

**Status:** 🔲 Not started

---

## Package checklist (maps to the five phases)

- [ ] Phase 1: `creative-direction-0.x.md` — approved (one aesthetic picked, 4 questions answered)
- [ ] Phase 2: `logo-concept-0.x.md` + rendered marks — approved (one direction picked)
- [ ] Phase 3: `brand-guidelines.pdf` — 5 colors (HEX+RGB+CMYK+Pantone), 3 fonts, approved
- [ ] Phase 4: Brand package folder set + `tokens.json` passes the handoff gate
- [ ] Phase 5: `guidelines.md` + `voice.md` — machine-readable extracts

## Assets folder

```
assets/
├── logo.png        ← Primary (transparent bg)
├── logo.svg        ← Vector
├── logo-dark.png   ← On dark backgrounds
├── favicon.ico
└── og-image.png    ← 1200×630
```

## Design tokens

```
tokens.json         ← copy from ../../tokens/_template/tokens.json, then replace primitives
typography.json     ← copy from ../../tokens/_template/typography.json
```

Build with: `BRAND=<name> node ... style-dictionary build --config ../../tokens/sd.config.mjs`
