 # VOITRA

A study companion app for students who need to follow lectures in a language they're still mastering. Voitra translates a lecture live, summarizes it afterward, and turns the new vocabulary into quick flashcard practice — all wrapped in a calm, Apple-like interface that switches between a light "Paper & Ink" theme by day and a dark "Night Lecture" theme after dark.

## What's in this repo

This repo currently holds **clickable HTML/CSS/JS prototypes** — not the production app. They exist to lock down visual design, navigation flow, and interaction details before the real native build starts.

| File | What it is |
|---|---|
| `voitra-prototype-v2.html` | **Start here.** The current, most complete clickable prototype — login/signup, Home, live translation, file upload, lecture summaries, vocabulary with XP-on-review, tokens (tucked into Settings), and a Day/Night theme toggle. |
| `voitra-prototype.html` | Earlier prototype version (six core screens, no auth/tokens/XP). Kept for reference. |
| `voitra-full-screens.html` | Static screen gallery — six screens shown side-by-side in both themes, no navigation. Useful for a quick visual overview. |
| `voitra-directions-sfpro.html` | Three early visual-direction explorations (Paper & Ink / Night Lecture / Soft Frost), rebuilt with SF Pro Rounded. |
| `voitra-directions.html` | The same three directions, original pass before the font switch. |
| `voitra-identity.html` | The first brand identity pass — logo, color palette, and typography reference. |
| `voitra-figma-handoff-spec.md` | Written spec (color tokens, type scale, spacing, component inventory) for rebuilding the design system in Figma. |

## How to view a prototype

These are self-contained HTML files — no build step, no install. Just open one in a browser:

```bash
open voitra-prototype-v2.html
```

Or double-click the file in Finder/Explorer. Everything runs client-side, including the Day/Night toggle and the screen navigation.

## Design system at a glance

**Fonts:** Display text uses `ui-rounded` (resolves to real **SF Pro Rounded** on macOS/iOS; falls back to Quicksand elsewhere). Body text uses `-apple-system` (SF Pro Text), falling back to Manrope.

**Color modes:**
- **Day — "Paper & Ink":** warm silver-to-orange gradient background, ink-dark text, orange (`#E8843D`) accent.
- **Night — "Night Lecture":** deep navy-black background, soft white text, electric cyan (`#1AF0C8`) accent.

Full token values, spacing scale, and component list are documented in `voitra-figma-handoff-spec.md`.

## Status

This is a **design prototype**, not a working app. There's no real speech-to-text, no real translation, no backend, and no live token/account system — all of that is mocked with static sample data so the interactions and visuals can be evaluated before any engineering work starts.

## Next steps

- Native iOS build in SwiftUI (visual/interaction reference: `voitra-prototype-v2.html`)
- Decide on a real speech-to-text + translation API and validate per-minute cost before the token economy numbers are finalized
- Figma rebuild of the design system using `voitra-figma-handoff-spec.md`, if a shared design file is needed for collaboration
