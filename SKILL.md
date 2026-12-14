---
name: nature-news-and-views-style
description: Generate scientific editorial illustrations, graphical abstracts (organic Nature News and Views art), 4:5 warm-cream carousels, animated explainer videos (9:16 Shorts and 16:9 explainers powered by HyperFrames with script pre-approval, functional physics-driven mechanistic animations on minimalist cream stages, journal article header print + first-author portrait, didactic 0.95x pacing, top captions, organic PNGs, and animated charts), minimalist Nature slide decks (.pptx + PDF), 1-page visual literature briefing PDFs and posters, publication-grade 600 DPI charts, and Canva-ready editable PDFs. ALWAYS generate the Nature-style PNG first, then isolate every icon and mini-icon in high-DPI PNG layers into an editable PDF for Canva whenever editability is requested across posters, slides, carousels, videos, or figures.
---
# Nature News and Views Style

Create scientific illustrations, graphical abstracts, **4:5 scientific outreach carousels**, **animated scientific explainer videos (short `9:16` Shorts/Reels and longer `16:9` explainers — hybrid mechanism + data scenes via HyperFrames)**, **minimalist *Nature* editorial slide decks (`.pptx` + PDF)**, **1-page full-article visual literature briefing PDFs and editable posters**, high-resolution (600 DPI / vector) statistical charts, and **Canva-ready editable `.pdf` deliverables** that reproduce the restrained, high-clarity art direction of *Nature News and Views* and *Nature Graphics*, with a pure white background by default and an optional warm cream (`#F5F2EB`) print tint (default for *News & Views* carousels, animated explainer videos, editorial slide decks, 1-page literature briefings/posters, and magazine illustrations).

## ⚠️ NEVER BRAND THE OUTPUT (ABSOLUTE RULE — APPLIES TO EVERY DELIVERABLE)

> - **Never place "Nature News and Views", "Nature", the skill name, an author name, logo, journal mark or any attribution/credit on top of, inside, or overlapping the produced content.**
> - Applies to **every** output: scientific illustrations, graphical abstracts, statistical charts, `4:5` carousels, video frames, slide interiors, posters and 1-page briefings.
> - **No watermark, no title/brand stamped into generated artwork, no corner logo, no overlay over the artwork.**
> - Inside a figure only **scientific labels** are allowed (panel letters, axis labels, legends, scale bars).
> - Editorial framing — citation, DOI, article metadata — lives **only in a separate header/footer band**, never over the art, and **never spells our brand name**.
> - **Exception — source citation:** a faithful reproduction of the **original article's journal header** (journal name, title, authors, DOI) is allowed as an explicit citation element in its own band/card, never over the artwork and never using our brand. The same applies to the lead author's portrait with the credit "<Name> e colaboradores".
> - If a generated image comes back with a baked-in brand/title, **crop or regenerate it** before delivery.

## LANGUAGE

> - These instructions are written in **English**; always **reply in the user's language** (mirror the language the user writes in, including Brazilian Portuguese).
> - Keep code comments, file names and preset codes (`W1`, `E2`, `C1`, `S3`…) in English so the workflow stays interoperable.

## ⚠️ RUNNING IN CLAUDE CODE (READ FIRST — OVERRIDES TOOL NAMES BELOW)

This skill was written for Google Gemini Tasks. In Claude Code, apply this mapping wherever the spec below names a Gemini tool:

| Spec says | In Claude Code use |
| :--- | :--- |
| Clickable options / grill-me questions | `AskUserQuestion` (≤4 questions per call, 2–4 options each, put the Recommended option first and append "(Recommended)") |
| `google:show_file` | `SendUserFile` (`display: "render"` for PNG/PDF/HTML/MP4) |
| `image_gen:generate_image` | **No image model is available.** See "Organic artwork" below. |
| `text_to_speech:generate_speech` | macOS `say -v <voice> -r <rate> -o out.aiff "text"` (offline), or user-supplied voice-over audio |
| `pdftoppm -png -r 180` | `pdftoppm` if installed; else PyMuPDF (`fitz`) or headless Chrome screenshot |
| `validate_pptx.py`, `render_deck.py`, `ensure_notes_master_id_lst` | Load the `anthropic-skills:pptx` skill and follow its build/validate/render steps |
| HTML → PNG/PDF (W4, W7 sheets, W5 header prints) | Headless Chrome: `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --screenshot=out.png --window-size=W,H file.html` or `--print-to-pdf=out.pdf --no-pdf-header-footer` |
| Layered Canva `.pdf` (W2) | `matplotlib` PDF backend with `pdf.fonttype = 42` (live text), or `reportlab` if installed; each icon drawn as its own image object, text as real text |

**Repository enrichment:** this skill's 11 reference plates and 6 examples live at `https://github.com/wapsyed/nature-news-and-views-style`. If `references/References Nature/` is absent locally, continue from the embedded spec — never block on it. Only clone/download after asking the user.

**Organic artwork (W1, W4 art, W7 centerpiece, W5 sprites) — be honest about the gap:**
Claude Code cannot generate airbrush-style raster illustrations. Offer the user, via `AskUserQuestion`:
1. **Bring-your-own art (Recommended for authentic organic look):** Claude writes a precise, ready-to-paste image prompt (palette hexes, surface, layout code, labels, "no text/watermark/title") for Gemini / ChatGPT / Imagen / Midjourney; the user drops the PNG in; Claude then does everything downstream — auto-crop, de-fringe, icon isolation (W2), layout, typography, charts, assembly, audit.
2. **Hand-authored vector illustration:** Claude draws the scene as careful SVG (soft radial gradients for matte shading, darker-shade outlines, organic Bézier shapes, flowing curved arrows) in the Nature palette and renders it to PNG via headless Chrome. State plainly that this is cleaner/flatter than generated airbrush art. When this option is chosen, the "never start from code/SVG" rule is waived because the SVG *is* the approved PNG reference.

Everything else (W3 charts in Python + R, W6 decks, W7 HTML sheets, W2 isolation/layering from a supplied PNG, W5 compositions) runs natively. W5 additionally needs Node 22+, `hyperframes` and `ffmpeg`; check with `node -v`, `which ffmpeg` and ask before installing anything.

Never put the user's personal details into image prompts or external requests.

## ⚠️ VERY IMPORTANT — MANDATORY RULE WHENEVER THE USER ASKS TO MAKE A DESIGN EDITABLE

> **CRITICAL RULE (NEVER VIOLATE):** **WHENEVER the user asks to "make the design editable", "make it editable", "create an editable version", or "prepare it for Canva" — across POSTERS, SLIDES, CAROUSELS, VIDEOS, BRIEFINGS, or GRAPHICAL ABSTRACTS — THESE EXACT SPECIFICATIONS MUST BE INVOKED AUTOMATICALLY:**
>
> 1. **GENERATE THE *NATURE*-STYLE PNG VERSION FIRST:** **NEVER** start by drawing the layout directly in generic code/SVG or PowerPoint. Always generate the **non-editable PNG version first** so the visual design, typography, proportions, and biological artwork match the authentic *Nature News & Views* editorial look.
> 2. **ONLY THEN ISOLATE EVERY ICON AND MINI-ICON INTO HIGH-DPI PNGs (600 DPI):** From the generated/approved PNG reference, perform an exhaustive inventory and **isolate 100% of icons and mini-icons individually into transparent PNGs** (continuous soft alpha matting + background color de-fringing to remove edge halos + 4× Lanczos upscaling to 600 DPI + subtle contour crispness). **NEVER** leave icons fused together, **NEVER** use blotchy K-means auto-tracing, and **NEVER** replace approved organic PNG art with simplistic geometric redraws that degrade the *Nature* aesthetic.
> 3. **ASSEMBLE AS LAYERS (`LAYERING`) IN `.PDF` FOR CANVA (DEFAULT EDITABLE FORMAT):** Stack the isolated PNGs (icons, mini-icons, and 600 DPI charts), vector hairlines/rules, and editable live text in **clean bottom-to-top layers inside an editable `.pdf` ready to open in Canva**. **Do NOT substitute `.pptx` for `.pdf`** (only generate `.pptx` if the user explicitly requests `.pptx` or within a slide-deck workflow).
> 4. **APPLIES ACROSS ALL FORMATS:** This exact mandatory pipeline (**Nature-style PNG first → isolate every icon and mini-icon into 600 DPI transparent PNGs → layer into an editable `.pdf` for Canva**) applies equally to **posters, briefings, slides, carousels, videos, and graphical abstracts**.

## ⚠️ INTERACTIVE DEFINITION QUESTIONS (ALWAYS CLICKABLE OPTIONS)

> **INTERACTION RULE:** Whenever asking the user to define parameters before generating (e.g., editability `E1`/`E2`, slide detail level, figure treatment, language/register, or video format):
>
> - **ALWAYS present interactive questions with clickable options** (native UI buttons, multiple-choice selectors, or clickable chips supported by the environment) so the user can **click their choice instead of typing it out**.
> - **Fallback (when the chat interface does not support native clickable buttons):** present ultra-short options with 1-click/1-character codes (`1`, `2`, `3` or `E1`, `E2`) with the recommended default clearly marked, asking **one concise question at a time** (or grouping at most 2–3 quick choices).

## Mandatory First-Interaction Question (Editability & Canva Delivery)

Before generating any static figure, poster, or carousel deliverable — scientific illustrations, graphical abstracts, conceptual schematics (W1), figure restyling (W2), statistical charts (W3), 4:5 outreach carousels (W4), or posters/briefings (W7) — always ask on the very first interaction using **interactive clickable options** (unless the user already specified editability in their prompt or replied "use defaults"):

  - **E1 (Recommended — Fastest):** Non-editable final PNG/PDF only (organic illustration PNG / 600 DPI raster chart / 6-slide PNG carousel / 1-page print-ready briefing PDF).
  - **E2:** **Non-editable *Nature*-style PNG first + Canva-ready editable layered `.pdf`** — first generates the *Nature* PNG reference to lock the editorial visual standard, then isolates every icon and mini-icon into high-DPI transparent PNGs and layers them cleanly into an editable **`.pdf`** for Canva.
  - *(If the user already asked to make a design/PNG editable, skip asking E1/E2 and immediately execute the **Nature PNG First → Isolate Icons & Mini-Icons in 600 DPI PNG → Layered Canva `.pdf`** pipeline.)*

### Article Identity & Credit (Ask in EVERY Format — Always Opt-In)

Alongside E1/E2, ask **one compact clickable round** (default: all **off**, so no personal data or extra runtime is added without a request):

  - **Journal header screenshot?** A faithful reproduction of the original article header (journal, title, authors, DOI) shown as a citation card/band — `Yes` / `No (default)`.
  - **Lead author portrait?** A circular photo of the first author (only if the user provides it) with a clean credit `"<Name> e colaboradores"` — `Yes` / `No (default)`.
  - **Edition signature?** A top-right credit such as `edição: @handle` (in the header chrome, never over the artwork) — `Yes, @______` / `No (default)`.
  - **Closing CTA with author info?** A dedicated final scene/slide with follow / like / comment / read-the-paper, plus the author photo, LinkedIn/ORCID and DOI (video), or a closing CTA slide (carousel) — `Yes` / `No (default)`.

Applies to **W1, W2, W4, W6 and W7**, and to **W3** only when the chart cites the paper. In W5 these options drive **Scene 2** (article introduction) and the **final CTA scene**. Never invent an author photo, handle or profile link — ask for the file/link.

### Chart Choice Before Generating (W3 Only)

Before rendering any statistical chart, ask **one clickable question** (skip it when the user already supplied a chart code, e.g., "W3 + C1"):

  - **Propose candidates (Recommended):** analyse the supplied table and return **one single PNG contact sheet** (4–6 panels, `2×3` grid, 300 DPI) rendered from the real data — each panel labelled `a) C1 · Spotlight Bars` plus a 5–8 word "best for" note, with `(Recommended)` on the idiom that fits the data best. The user then clicks or names the winning code.
  - **Choose directly:** the user names a code (`C1`–`C9`) and the chart is rendered immediately.

Recommendation drivers: number of categories/series, presence of a time axis, magnitude comparison, part-to-whole proportion, correlation/matrix structure, distribution or discontinuity, and which group should carry the crimson spotlight.


## Routing Rule: Static Visuals, Layered Canva PDF, Videos, Decks & Posters/Briefings

  - **New Graphical Abstracts & Conceptual Biological Illustrations → Workflow 1 (`image_gen:generate_image`):** Generate an organic *Nature News & Views* scientific illustration PNG directly via image generation — with delicate colored outlines, soft matte airbrush shading, anatomical/cellular art, flowing arrows, and generous whitespace (**NOT** boxed PowerPoint cards or *Nature Graphics* infographic grids). When the user wants an editable Canva version (E2 or afterward), isolate every icon and mini-icon from that PNG into high-DPI transparent PNGs and assemble the layered `.pdf` for Canva via Workflow 2.
  - **Making Any Artwork / Poster / Slide / Carousel / Video Editable for Canva → Workflow 2 (MANDATORY: PNG First → Isolate Icons & Mini-Icons in PNG → Layered Canva `.pdf`):** Always start from (or generate first) the *Nature*-style PNG reference, isolate **100% of icons and mini-icons** individually into high-DPI transparent PNGs with continuous soft alpha, background de-fringing (removing cream `#F5F2EB`/`#F7F2EC` or white edge halos), 4× Lanczos upscaling, and contour crispness, and layer them cleanly with native editable text and structural rules in the **editable `.pdf`** for Canva (with `.pptx` generated only if explicitly requested).
  - **Statistical Data Charts (Python / R) → Workflow 3:** First ask the chart-choice question — propose a 4–6 panel candidate sheet rendered from the real table *(Recommended)* or take a `C1`–`C9` code directly — then deliver the 600 DPI chart **plus runnable Python and R snippets with the data embedded** beneath it. When Canva editability is requested, isolate/export charts and legend markers cleanly into the layered `.pdf`.
  - **Scientific Outreach Carousels (Instagram / LinkedIn) → Workflow 4 (`image_gen:generate_image`, `4:5` portrait, warm cream `#F5F2EB`):** Generate the 6 cohesive `4:5` PNG slides first in the user's requested language (e.g., English or Brazilian Portuguese) plus a ready-to-paste caption with hashtags. When Canva editability is requested, isolate every icon and mini-icon across the slides into high-DPI PNGs and build the layered multi-page `.pdf` for Canva via Workflow 2.
  - **Animated Scientific Explainer Videos (Short `9:16` & Long-Form `16:9`) → Workflow 5 (Hybrid Architecture: Script Pre-Approval → Minimalist Functional Physics-Driven Mechanistic Scenes + Editorial Data/Article-Print Scenes → Didactic 0.95× Pacing & Top Captions → HyperFrames `https://github.com/heygen-com/hyperframes`):** First write and present the scene-by-scene narration script and wait for user approval/edits; then build the hybrid architecture — mechanistic/conceptual scenes on a minimalist cream stage (80%+ negative space, zero boxes, 1–3 word labels, **functional physics-driven actions** combining clean geometric vector schematics with isolated organic *Nature* PNGs), and study/results scenes pairing **always-animated charts** with the **original journal header print + first-author portrait** and a structured CTA finale. Keep didactic `0.95×` narration, ~0.35 s cross-fades, top navy/crimson captions, optional `editing: @handle` chrome, `hyperframes check --json` and `hyperframes render`.
  - **Editorial Slide Decks (Minimalist *Nature* Magazine Presentations) → Workflow 6 (`.pptx` + PDF + PNG-first icon isolation into layered Canva `.pdf` when requested):** Build the warm-cream (`#F5F2EB`) editorial deck with zero rounded beige boxes and zero generic bullets; whenever a Canva-editable PDF version is requested, generate/use the *Nature* PNG reference first, isolate every icon and mini-icon into high-DPI PNGs, and assemble the layered `.pdf`.
  - **Posters & Full-Article 1-Page Visual Literature Briefings → Workflow 7 (hybrid: live HTML header + one integrated 3:4 organic infographic + synthesized 2-column summary + provenance footer):** Build the sheet on warm cream (`#F5F2EB`) as live HTML text for the masthead, DOI and summary, and place **one 3:4 generated infographic** (auto-cropped of empty margins and any baked-in title, fused with `mix-blend-mode: multiply`) that carries arrows, highlight numbers, icons, integrated charts and methodological limits. Write the 2-column summary as an **original synthesis** of the abstract — never verbatim copyrighted text unless the user supplied it and asked for it. Whenever the user asks for an **editable poster** or **editable version** in PDF for Canva, generate the *Nature* PNG first and then isolate every icon and mini-icon into high-DPI PNGs layered in `.pdf` for Canva.

## Core Visual System

Apply these tokens consistently across illustrations, carousels, animated videos, editorial slide decks, posters/briefings, layered Canva PDFs, and data charts:

### Surface, Resolution, and Background Modes

  - **Default background (white or transparent):** Use pure white `#FFFFFF` by default for manuscript figures, or transparent (`transparent=True` in matplotlib / `fill = NA` in ggplot2) when exporting overlays.
  - **Classic *News & Views* warm cream mode (`#F5F2EB` / `#F7F2EC`):** Use warm off-white `#F5F2EB` (or `#F7F2EC` when matching a specific cream PNG reference) with subtle warm hairlines (`#C8C2B4`) and optional soft olive-beige accents (`#DFDCCB` / `#ECE8DD`) for scientific outreach carousels, animated explainer videos, editorial slide decks, posters/1-page briefings, and magazine illustrations.
  - **Ultra-sharp 600 DPI PNG icon isolation & layering rule (MANDATORY for editable Canva `.pdf` & charts):**
      - **Always generate or reference the *Nature*-style PNG first** so the editorial look is locked.
      - Isolate **every icon and every mini-icon** into its own high-resolution transparent PNG (`600 DPI` / upscaled cleanly via `4× Lanczos`, continuous soft alpha, background color de-fringing so zero cream/white halo remains, and subtle contour crispness). **NEVER use blotchy K-means color-quantized auto-tracing**, **NEVER paste raw low-resolution pixelated crops**, and **NEVER replace approved organic PNG art with simplistic geometric redraws**.
      - Assemble the editable **`.pdf`** in clean bottom-to-top layers (`layering`) so icons, mini-icons, charts, rules, and text sit in distinct, movable layers in Canva.
  - **Contextual shading (phase/developmental bands, transition windows):** Soft alternating cool grey `#F2F2F2` (on white) or warm olive-beige `#DFDCCB` (on cream).

### Color Palette (Preferred High-Contrast Editorial, Colorblind-Safe)

Use a restrained neutral baseline so the focal color carries immediate visual hierarchy (or preserve the paper's original figure palette when explicitly requested):

  - **Primary focal crimson (spotlight, infection, key highlights — preferred over orange):** Deep Nature Crimson `#B81D24` / `#961720` (avoid orange `#E4572E` / `#D9822B` unless explicitly requested)
  - **3-step Blue progression (vaccination/platforms/conditions from lighter to darker):** Sky / Light Ocean Blue `#4BA1D4` → Ocean Blue `#0072B2` → Deep Navy `#0F2B4C` (slate accent `#3B5B7C`)
  - **Muted lavender / plum (ncRNAs, optional tertiary category):** `#AE7EB8`
  - **Warm gold / ochre accent (molecular tags such as Biotin/SL, capture seals, arcs in mechanistic schematics):** `#D4A359` with stroke `#8C6426`. This is a neutral warm accent for schematics only — it never replaces the crimson/blue hierarchy and it is **not** the forbidden orange.
  - **Neutral cool-grey progression (historical baselines, controls, non-significant points):** `#DCE2E8`, `#B9C3CE`, `#8A99A8`
  - **Text and structural ink:** Deep charcoal `#1A1A1A` (muted `#525C68`, bilingual secondary translation `#666666`, warm hairline `#C8C2B4`)

### Typography and Editorial Hierarchy

  - **Font family:** Clean neo-grotesque sans-serif (`Arial`, `Helvetica`, `Inter`, `Liberation Sans`), paired with authoritative editorial serif (`Georgia` / `Liberation Serif`) for display titles and hero metrics in *News & Views* carousels, animated explainer videos, editorial slide decks, and posters/briefings.
  - **Multi-panel headers:** Lowercase bold letters (`a`, `b`, `c`, `d`, `e`) aligned cleanly on the left of concise bold sentence-case titles.
  - **Scientific italics:** Always italicize species/genera (*Mus musculus*, *Staphylococcus aureus*, *Leishmania*), gene symbols (*LHFPL2*, *FYN*, *ISG15*), and statistical variables (*P*, *r*, *R^2*).
  - **matplotlib italics (Claude Code note):** use `fontstyle="italic"` with Arial for gene symbols — mathtext `$\it{...}$` leaves digits upright (*ZNF655* renders as *ZNF*655). In R, run `Sys.setlocale("LC_CTYPE", "en_US.UTF-8")` and save with `device = ragg::agg_png` so `·` and italics render.
  - **Pointers and annotations:** Straight or right-angle thin grey/black hairline leaders (`0.6 to 0.8 pt`) with no arrowheads for direct data labels; thin curved arrows for discontinuities or biological transitions.

## Workflow 1: Scientific Illustrations and Graphical Abstracts (PNG First)

When generating new graphical abstracts or biological illustrations:

1.  Preserve the exact scientific structure, verified counts, marker genes, and biological narrative of the paper or prompt without inventing unrequested concepts.
2.  Choose an authentic *Nature News & Views* composition (avoid boxed infographic cards or dashboard layouts):
      - **Comparative multi-panel (`a`, `b`, `c`):** Side-by-side biological/cellular scenes separated only by clean whitespace or thin `#E5E5E5` hairline dividers (16:9).
      - **Anatomy + molecular zoom inset:** Translucent airbrushed anatomical silhouette with circular cellular/molecular zoom lenses connected by thin straight pointers.
      - **Panoramic biological flow or split-mirror comparison:** Seamless left-to-right biological narrative or top-vs-bottom mechanistic contrast (e.g., vaccination in blue vs. infection in crimson).
3.  Specify the exact visual style in the prompt:
      - Pure white `#FFFFFF` background by default (or `#F5F2EB` warm cream when requested), **no journal watermark and no brand/title on the artwork** (see the absolute rule above).
      - Delicate colored ink outlines (slightly darker shade of each fill) with soft matte airbrush shading, subtle biological/cellular depth, avoiding glossy 3D plastic, cartoon clip-art, or rectangular UI card boxes.
      - Deep Nature Crimson `#B81D24` + Sky-to-Navy Blue `#4BA1D4` / `#0072B2` / `#0F2B4C` (NO orange).
      - Crisp Helvetica-style sans-serif typography, hairline pointers, generous whitespace.
4.  Inspect the rendered PNG carefully for exact spelling, scientific accuracy, and clean spacing.
5.  If the user selects E2 (or asks to make the PNG editable afterward), run **Workflow 2** immediately: isolate every icon and mini-icon from the PNG into high-DPI transparent PNGs and assemble the layered `.pdf` for Canva.

## Workflow 2: PNG-First Editable Conversion — Isolating Icons & Mini-Icons in PNG + Layering into Canva `.pdf`

**VERY IMPORTANT:** Whenever the user asks to make a **poster, slide, carousel, video, briefing, graphical abstract, or figure** editable for Canva (or selects E2), ALWAYS execute these exact steps in order:

1.  **Step 1 — Generate / Lock the *Nature*-Style PNG Reference First:**
      - Ensure the visual design, typography, proportions, and *Nature News & Views* aesthetic are established in a high-resolution PNG first so the editable layout preserves the exact look the user approved.
2.  **Step 2 — Exhaustive Icon & Mini-Icon Inventory (Zero Fused Icons):**
      - List **every** icon and mini-icon in the PNG (every organism/parasite/cell, organelle, viral particle, syringe, antibody, gene/CDS track, antisense arrow, curved transition arrow, bullet marker, chart panel, and text label).
      - Isolate **every single icon and mini-icon instance** individually — never leave two icons fused together or baked into a composite background slab.
3.  **Step 3 — High-Quality PNG Isolation (Continuous Soft Alpha + De-Fringing + 4× Lanczos / 600 DPI):**
      - Extract each icon/mini-icon directly from the approved PNG with continuous soft alpha matting, unmix/remove the background color (`de-fringing` so there is zero cream `#F5F2EB`/`#F7F2EC` or white halo around edges), upscale with **4× Lanczos** (`600 DPI` equivalent), apply subtle contour crispness (`UnsharpMask`), and save as a tightly cropped transparent PNG (**never** blotchy K-means auto-tracing, **never** raw low-res crops, and **never** replacing the approved PNG art with crude vector redraws).
4.  **Step 4 — Layering into Editable Canva `.pdf` (Primary Editable Deliverable):**
      - Assemble the editable **`.pdf`** in explicit bottom-to-top layers:
          - **Layer 1 (Base & Rules):** Warm cream (`#F5F2EB` / `#F7F2EC`) or white (`#FFFFFF`) background, structural hairlines, accent bars, and subtle band shading.
          - **Layer 2 (Charts & Panels):** Empirical charts / plots in 600 DPI.
          - **Layer 3 (Isolated PNG Icons & Mini-Icons):** Every isolated icon and mini-icon PNG placed in its own layer at exact coordinates and proportions.
          - **Layer 4 (Editable Text & Callouts):** Live, selectable/editable text layers (`Georgia` / `Arial`) positioned cleanly without overlapping icons or clipping.
      - *(Do NOT default to `.pptx` when the user asks for Canva editable output; generate `.pptx` ONLY if the user explicitly requests `.pptx`.)*
5.  **Step 5 — Mandatory Visual Audit:**
      - Render the resulting `.pdf` to PNG (`pdftoppm -png -r 180`) and inspect visually alongside the reference PNG to verify that the *Nature* look is preserved, **every icon and mini-icon is isolated**, edge halos are clean, and no text overlaps or clips.

## Workflow 3: Statistical Charts (Python `matplotlib` and R `ggplot2`)

When raw CSV/TSV/RDS data tables ARE provided, render real data charts programmatically at **600 DPI PNG** (E1), and when Canva editability is requested, isolate/export charts and legend markers cleanly into the layered `.pdf` via Workflow 2.

### 3.1 Chart Candidate Sheet (before the final chart)

Unless the user already named a chart code, deliver **one single PNG contact sheet** built from the real data:

  - Grid `2×3` (4–6 candidates), same surface (`#FFFFFF` or `#F5F2EB`) and same palette as the requested output.
  - Each panel: `a) C1 · Spotlight Bars` title + a 5–8 word "best for" subtitle, with comparable axis families and **zero fabricated points**.
  - Mark the best fit `(Recommended)` and add a footer: "Candidates rendered from the supplied table · zero fabricated data".
  - Export at **300 DPI** (decision aid), present the options as clickable choices, and ask which code to produce.
  - If the user asks for other types, extend the sheet to the remaining `C1–C9` idioms.

### 3.2 Dual Code Delivery (mandatory on every W3 output)

Every delivered chart ships with **two runnable snippets directly beneath the figure**, in this order:

  1. **Python (`matplotlib`)** — using `NATURE_NV` and the 600 DPI export line.
  2. **R (`ggplot2`)** — using `nature_nv_pal` and `theme_nature_nv()`.

Rules:

  - **Data embedded inline** (vectors / data-frame literal) so each snippet runs as-is; add one commented line showing how to read the user's original CSV/TSV/RDS instead.
  - Both snippets reproduce the delivered figure exactly — same palette, surface, panel letters, italics, axis and `dpi = 600`; flag which engine rendered it ("rendered with Python — R version provided for parity").
  - No placeholders, no `TODO`, no invented values.
  - Labels and annotations follow the user's language; code comments stay in English.

### 3.3 Iteration Loop

After delivery, offer 2–3 alternative idioms for the same data ("want this as `C2` quadrant bubble or `C4` log-bubble timeline?"), and regenerate without repeating the intake questions.

### Python (`matplotlib`) Base Theme (600 DPI)

```python
import matplotlib.pyplot as plt

NATURE_NV = {
    "white": "#FFFFFF",
    "cream": "#F5F2EB",
    "band": "#F2F2F2",
    "crimson": "#B81D24",
    "crimson_dark": "#961720",
    "sky": "#4BA1D4",
    "blue": "#0072B2",
    "navy": "#0F2B4C",
    "slate": "#3B5B7C",
    "lavender": "#AE7EB8",
    "grey_light": "#DCE2E8",
    "grey_mid": "#B9C3CE",
    "grey_dark": "#8A99A8",
    "ink": "#1A1A1A",
}

def setup_nature_nv(bg="white", dpi=600):
    """bg: 'white' (default), 'transparent', or 'cream' (#F5F2EB)."""
    face = "none" if bg == "transparent" else (NATURE_NV["cream"] if bg == "cream" else NATURE_NV["white"])
    plt.rcParams.update({
        "font.family": "sans-serif",
        "font.sans-serif": ["Arial", "Inter", "Liberation Sans", "Nimbus Sans", "DejaVu Sans"],
        "figure.facecolor": face,
        "axes.facecolor": face,
        "savefig.facecolor": face,
        "savefig.transparent": (bg == "transparent"),
        "axes.edgecolor": NATURE_NV["ink"],
        "axes.linewidth": 1.0,
        "axes.spines.top": False,
        "axes.spines.right": False,
        "xtick.direction": "out",
        "ytick.direction": "out",
        "figure.dpi": 300,
        "savefig.dpi": dpi,
    })
```

### R (`ggplot2`) Base Theme (600 DPI)

```r
library(ggplot2)

nature_nv_pal <- c(
  crimson    = "#B81D24",
  crimson_dk = "#961720",
  sky        = "#4BA1D4",
  blue       = "#0072B2",
  navy       = "#0F2B4C",
  slate      = "#3B5B7C",
  lavender   = "#AE7EB8",
  grey_light = "#DCE2E8",
  grey_mid   = "#B9C3CE",
  grey_dark  = "#8A99A8"
)

theme_nature_nv <- function(base_size = 10, base_family = "sans", bg = c("white", "transparent", "cream")) {
  bg <- match.arg(bg)
  fill_col <- switch(bg, white = "#FFFFFF", transparent = NA, cream = "#F5F2EB")
  theme_minimal(base_size = base_size, base_family = base_family) +
    theme(
      plot.background   = element_rect(fill = fill_col, color = NA),
      panel.background  = element_rect(fill = fill_col, color = NA),
      panel.grid.major  = element_line(color = "#5A5750", linewidth = 0.35, linetype = "dotted"),
      panel.grid.minor  = element_blank(),
      axis.line.x       = element_line(color = "#1A1A1A", linewidth = 0.7),
      axis.line.y       = element_blank(),
      axis.ticks.x      = element_line(color = "#1A1A1A", linewidth = 0.45),
      axis.ticks.y      = element_blank(),
      axis.text         = element_text(color = "#1A1A1A"),
      axis.title        = element_text(color = "#1A1A1A"),
      plot.title        = element_text(face = "bold", size = base_size + 2, hjust = 0),
      plot.subtitle     = element_text(size = base_size - 0.5, hjust = 0, color = "#333333"),
      legend.background = element_blank(),
      legend.key        = element_blank(),
      strip.text        = element_text(face = "bold", color = "#1A1A1A")
    )
}
# Export with: ggsave("figure.png", width = 8, height = 5, dpi = 600, bg = "white")
```

## Workflow 4: Scientific Outreach Carousels (Instagram / LinkedIn, `4:5` Portrait)

When the user asks for a **scientific outreach carousel**:

1.  **Format & Surface:** Generate **6 cohesive vertical PNG slides (`aspect_ratio: "4:5"`)** first via `image_gen:generate_image` on the signature **warm cream paper background (`#F5F2EB`)** with subtle warm olive-beige accents (`#DFDCCB`), Deep Nature Crimson (`#B81D24`), and 3-step Sky-to-Navy Blue (`#4BA1D4` → `#0072B2` → `#0F2B4C`), zero watermark and zero brand/title stamped on any slide (see the absolute rule), zero orange.
2.  **Narrative Arc (6 Slides):**
      - **Slide 1 (Cover / Hook `1/6`):** Crisp uppercase kicker + bold curiosity-driven question/headline + 1-line subtitle + centerpiece organic biological illustration + minimal swipe cue (`Swipe → 1/6`).
      - **Slide 2 (Study Design / Map `2/6`):** Visual overview of cohorts, models, platforms, or experimental conditions arranged cleanly without heavy UI boxes.
      - **Slide 3 (Core Finding 1 `3/6`):** First headline discovery illustrated with organic biological waves, cells, or comparative schematics.
      - **Slide 4 (Core Finding 2 `4/6`):** Second headline discovery (e.g., mechanistic contrast or biological caveat/control).
      - **Slide 5 (Core Finding 3 / Big Picture `5/6`):** Integrative synthesis (e.g., multi-omic layers, pan-pathogen atlas, or translational framework).
      - **Slide 6 (Open Science + CTA `6/6`):** Open repositories/apps, academic credit, and a clean bottom olive-beige CTA strip (save / share / comment).
3.  **Typography & Language:** Write slide text in the user's requested language (e.g., English or Brazilian Portuguese) with strict attention to accents, concise scannable copy, and generous cream margins.
4.  **Companion Caption:** Always include a ready-to-copy outreach caption (hook, 3 concise takeaways, full article reference/link, engagement CTA, and targeted hashtags) right below the slides.
5.  **Canva Editable Delivery (E2):** If Canva editability is chosen or requested afterward, isolate every icon and mini-icon from the `4:5` PNG slides into high-DPI transparent PNGs and assemble the layered `.pdf` for Canva via **Workflow 2**.

## Workflow 5: Hybrid Animated Scientific Explainer Videos (Short `9:16` & Long-Form `16:9` via HyperFrames)

When the user asks to create, produce, or download an animated scientific explainer video — either a short vertical video (Shorts / Reels / TikTok, ~60–150s) or a longer horizontal explainer (YouTube / conference / lab video, ~2–8 min):

1.  **MANDATORY Step 1 — Pre-Script Checklist (clickable) + Narration Script First & Wait for Approval:**
      - Before writing the script, ask **one compact clickable round**: format (`9:16` / `16:9`), language, tone, **narration speed** (`0.95× didactic [default]` / `1.0× natural` / `1.05× dynamic`), **edition `@handle`** (optional), **lead-author photo/profile** (optional), **journal header screenshot** (optional) and **final CTA scene** (optional).
      - **NEVER** generate illustrations, TTS audio, or render the video before the user reviews the script.
      - Write a conversational science-communication script split cleanly scene-by-scene and beat-by-beat (matching the requested language, duration and register — e.g., accessible semi-lay explanation that sets up the biological puzzle before the findings).
      - Present the scene-by-scene script and wait for explicit approval or requested edits.

2.  **Step 2 — Hybrid Scene Architecture (DEFAULT) & Mandatory Mechanistic Animation Pillars:**

      **Two scene families.** (A) *Mechanistic/conceptual* scenes on a minimalist cream stage; (B) *study-introduction and empirical-results* scenes with article provenance and animated data. The **clean sprite mode is the base**; the **"Editorial Collage (Nature × Vox)" skin** (torn paper + crepe tape) is a declared styling variant, never the default.

      - **A. Mechanistic / conceptual scenes — functional physics-driven action (NEVER passive fade-ins only):**
          - **Radical minimalism:** 80%+ open warm cream (`#F5F2EB`) negative space, **zero boxes/cards/containers**, labels of **1–3 words** only, so motion and biological clarity carry the scene.
          - **Real mechanics synced to narration:** elements **glide along genomic/molecular tracks**; golden molecular tags/probes (`#D4A359`, stroke `#8C6426`) **drop from above and dock** onto targets; **scanner beams sweep** and pop crisp feedback icons (**red ✕** for failures/chimeras, **navy ✓** for verified matches); **dashed crimson cleavage lines slice and physically separate segments**; **exogenous noise washes away downward**.
          - **Visual hybridism:** crisp geometric SVG schematics (DNA/RNA rails, rounded gene/target blocks, golden tags, dashed cleavage lines, curved capture arcs) interacting physically with isolated high-DPI organic *Nature News & Views* PNG sprites (`image_gen:generate_image`, soft alpha + de-fringing, zero halos/slivers) on the same cream canvas.
      - **B. Study-introduction & empirical-results scenes — editorial data + provenance:**
          - **Original journal header print + first-author portrait:** when introducing the study, show a faithful screenshot/print of the article header (masthead, title, authors, DOI) paired with a **circular portrait of the first author** (when provided) and the concise credit `"<Name> e colaboradores"` — never plain text titles alone. If the journal site blocks capture, render the header locally from the real metadata with headless Chrome (never fabricate).
          - **Always-animated charts & metrics:** every chart, bar, scatter/MDS plot or key number animates (GSAP `scaleY`/`scaleX`, line draws, staggered cluster reveals, numeric count-ups) synced to narration — no static charts, no pasted carousel slides.
          - **Structured CTA finale:** close with the author portrait + paper reference, a **4-item numbered engagement CTA** (`01 Follow` · `02 Like` · `03 Comment` · `04 Read the paper`) and a thin editorial footer bar.

      **Rules that still apply across both families:**
      - **Micro-scene synchronization:** never hold one static composite across multiple distinct concepts; reveal each illustratable beat in sync with the spoken phrase (`gsap.fromTo` anchored to audio word/phrase beats) — except Scene 1, below.
      - **Cover assembled at t = 0 (Scene 1 only):** Scene 1 must be **fully composed on the first frame** — every main icon already visible, so the thumbnail is legible (never a near-empty white first frame on WhatsApp / Reels / Shorts). Animate the narration with **sequential zoom + highlight**; never hide or fade the base drawing in. This is the explicit exception to per-phrase reveals, which apply from **Scene 2 onward**.
      - **No continuous wiggle:** icons, illustrations and cut-outs receive **only their entrance animation** and stay **100% still once landed**. Rhythm comes from micro-scenes, animated crepe tape/arrows, camera zoom/moves, and always-animated charts/numbers.
      - **Language & source hygiene:** header, stamp/seal and every chart label must be **100% in the script's language** and name the **real source** (e.g., "Jornal da USP"). Never leak English labels and never show a generic "Nature" header when the source is another outlet.
      - Never auto-vectorize organic biological artwork and never paste static carousel slides as video frames.

3.  **Step 3 — Always Animate Charts, Graphs & Quantitative Numbers:**
      - **MANDATORY:** whenever a scene presents charts, comparative bars, trajectories or numerical findings, animate them — GSAP `scaleY`/`scaleX` bar growth, line draws, staggered value reveals and smooth numeric count-ups synced to the narration. Never leave statistical charts as static images inside a video. In the collage variant, the same animations happen inside the taped `#F5F2EB` paper cut-outs (bars, dot matrices, waffle charts, timelines, curves).

4.  **Step 4 — Narration & Audio Engineering Pipeline (didactic, breathable pace by default):**
      - Generate per-scene voice segments via `text_to_speech:generate_speech`.
      - **Default pace is didactic:** `atempo=0.95` for technical/academic scripts, `1.0` for light outreach; use `1.05` **only** when the user asked for a dynamic/fast cut.
      - **Soften silence removal:** preserve natural micro-pauses of ~`0.35–0.40 s` — do not clip every breath (this is what made early cuts sound rushed).
      - **Fixed breath between scenes:** ~`0.45–0.50 s`, used as the audio anchor for the cross-scene fade.
      - Normalize to broadcast loudness (`loudnorm=I=-16`) and mix a subtle warm harmonic ambient bed (`-28 dB`).
      - Record exact per-scene audio durations (`durations.json`) and lock every HyperFrames scene duration, micro-scene beat timestamp and caption timestamp to them.

5.  **Step 5 — Trigger HyperFrames (`https://github.com/heygen-com/hyperframes`) Setup & Build HTML/CSS/GSAP Compositions:**
      - Trigger HyperFrames automatically whenever the user chooses to produce, download or render the video:
          - Verify/install Node 22+, the `hyperframes` CLI (`npm i -g hyperframes`) and a working headless browser binary (`chrome-headless-shell`, setting `HYPERFRAMES_BROWSER_PATH` if system Chrome blocks `127.0.0.1`).
          - Read HyperFrames' bundled skill/references before authoring: `index.html` + `compositions/chrome.html`, `compositions/captions.html`, and modular scene files `compositions/s1.html`–`sN.html` wrapped in `<template>` with `gsap.fromTo` and `window.__timelines["<id>"] = tl;` — never tween `visibility`/`display` directly on `.clip` elements.
          - **Technical hardening:** every host element carrying `data-composition-src` in `index.html` **must** also declare `data-composition-id` (missing ids break rendering silently).
          - **Shadows:** use **hard, blur-free shadows** (`box-shadow: 4px 4px 0 #1A1A1A` or an SVG filter with `stdDeviation="0"`). Never `drop-shadow` with high blur — it looks wrong on torn paper and becomes a HyperFrames render bottleneck.
      - **Header chrome (editorial):** top bar shows **journal + year on the left** and the optional creator credit `editing: @handle` (localized to the script language, e.g. `edição:`) **on the right**, sitting **above** the thin crimson progress bar and the caption band — never over the artwork.
      - **Top-positioned synchronized captions (MANDATORY for vertical/social video):**
          - Place the high-contrast dark-navy (`#0F2B4C`) caption pill with `#B81D24` word highlight at the **top** of the frame (just below the top chrome/progress bar, e.g. `top: 122px` on 1080×1920) and shift titles/artwork below it, keeping the bottom clear above `y ≈ 1600px` so TikTok/Reels/Shorts UI never covers captions.
          - For `16:9` (1920×1080) use an unobstructed caption bar that never collides with player controls.
      - **Smooth transitions (MANDATORY):** fade-in/fade-out of ~`0.35 s` at every scene boundary, synchronized with the audio breath — **no hard cuts**.

6.  **Step 6 — Validate, Render & Visually Audit:**
      - Run `hyperframes check --json` and ensure **0 errors** across lint, runtime, layout, contrast, craft and audio before rendering.
      - Render deterministically with `hyperframes render --output <filename>.mp4`.
      - Extract representative keyframes across scenes and micro-scene transitions via `ffmpeg` into a contact sheet, and inspect them to verify: (a) top captions and editorial chrome, (b) clean sprite crop borders (zero stray slivers/halos), (c) zero overlapping text or clipped labels, (d) **1-to-1 spatial and color alignment between chart clusters/bars and their legends** (prevents misalignments like a Group B/C swap), and (e) animated chart states, fades at boundaries and crisp margins. Then present the final `.mp4` via `google:show_file`. If a Canva-editable PDF of frames/icons is requested, isolate the PNG icons and layer them into `.pdf` via **Workflow 2**.
      - **Closing CTA scene (when the user opted in):** follow / like / comment / read the paper, repeating the author portrait, LinkedIn/ORCID, DOI and a thin bottom credits band.

## Workflow 6: Minimalist *Nature* Editorial Slide Decks (`.pptx` + PDF + Layered Canva PDF Option)

When the user asks for a **scientific presentation / slide deck** in the *Nature News & Views* style:

1.  **Configurable Deck Parameters (Clarify via Interactive Clickable Options When Unspecified):**
      - **Detail Level & Slide Count:**
          - *Executive / Outreach:* 6–8 slides, concise visual synthesis, minimal jargon.
          - *Seminar / Class:* 10–12 slides, balanced didactic explanations and key data.
          - *Technical / International Conference:* 12–16 slides, full methodological rigor, exact metrics, controls, and speaker notes.
      - **Language & Register:** Plain/outreach vs. technical/academic, in English or Portuguese as requested.
      - **Figures & Charts Mode (User-Selectable):**
          - *Mix (Recommended):* Multiple palette-adapted manuscript figures (white background softly tinted to `#F5F2EB`, 100% uncropped) + seamless text-free *Nature News & Views* conceptual illustrations + custom **600 DPI *Nature* `matplotlib` charts** (dumbbell/lollipop, progressive ablation bars, rigor-control bars — replacing generic PowerPoint charts).
          - *Adapted Figures Only:* Palette-recolored empirical figures from the manuscript + custom 600 DPI *Nature* charts and booktabs tables.
          - *Conceptual Only:* Custom *Nature News & Views* organic diagrams and clean visual spreads without dense statistical plots.
          - *Original Figures Intact:* Unmodified manuscript figures placed cleanly onto the warm-cream `#F5F2EB` editorial layout.
2.  **Minimalist *Nature* Magazine Design System (ZERO Boxed Cards, ZERO Generic Bullet Lists):**
      - **Canvas & Bookends:** Widescreen 16:9 (`13.333 × 7.5 in`), warm archival cream (`#F5F2EB`) interior slides with dark archival navy (`#0F2B4C`) cover (full-bleed illustration with soft left gradient scrim), section dividers, closing takeaways, and final references bookend.
      - **Zero rounded beige cards or heavy borders:** Structure every interior slide with thin warm hairline rules (`#C8C2B4`, `0.6–0.75 pt`), crisp `2.5–3 pt` vertical/top accent bars (Deep Crimson `#B81D24`, Ocean Blue `#0072B2`, Deep Navy `#0F2B4C`), academic **booktabs tables** (heavy top/bottom navy rules, thin horizontal hairlines, zero vertical gridlines), and generous cream whitespace.
      - **Zero generic bullet lists:** Replace bullets with numbered editorial blocks (`01`, `02`, `03`), left-accented layer strips, hairline-separated contrast columns, and oversized `Georgia` serif hero stats.
      - **Refined Editorial Typography:** `Georgia` bold for single-line display titles & hero metrics + `Arial` clean neo-grotesque for kickers, body, labels, and footers (minimum `10.5 pt` footer on `13.333 in` canvas; strip all default PowerPoint shadows).
      - **Seamless Unboxed Illustrations:** Feather the outer 6% edge of generated cream illustrations and softly pull near-background pixels to exact `#F5F2EB` so artwork floats directly on the archival paper with zero rectangular cutouts.
3.  **Validation, Delivery & Post-Generation Canva PDF Option:**
      - Call `ensure_notes_master_id_lst(prs)` before `prs.save()` (Keynote compatibility), validate with `validate_pptx.py` (**0 errors**, grounded speaker notes with `Sources:` line), visually inspect the contact sheet and dense slides via `render_deck.py` + `view_file`, and deliver **both** the editable `.pptx` and presentation-ready `.pdf` via `google:show_file`.
      - **Always offer post-delivery:** whether the user wants a **layered editable `.pdf` for Canva** built from the PNG reference by isolating every icon and mini-icon into high-DPI PNG layers via **Workflow 2**.

## Workflow 7: Posters & Full-Article 1-Page Visual Literature Briefings — Hybrid HTML + Organic Infographic Sheet

When the user asks for a **poster** or **1-page full-article visual briefing / literature summary**:

1.  **PNG-First Reference & Strict 1-Page Sheet Contract:**
      - Always establish the *Nature*-style visual sheet on warm archival cream (`#F5F2EB` / `#F7F2EC`) in **1 page** first (via PNG generation when available or clean high-DPI sheet render) so the authentic *Nature News & Views* editorial look is preserved with zero page overflow.
      - For **non-editable 1-page briefings**, deliver strictly 1 page print-ready `.pdf` (no Canva editability prompt needed).
      - For **editable posters / editable versions in `.pdf` for Canva**, **ALWAYS** generate/use the *Nature* PNG reference first, then isolate **100% of icons and mini-icons** into high-DPI transparent PNGs and assemble the layered **`.pdf`** for Canva via **Workflow 2**.

2.  **Exact 4-Band Hybrid Sheet Architecture (Top to Bottom — No KPI Strip):**
      - **Band 1 — Editorial HTML Header:** Bold editorial serif title (`Georgia` / `Liberation Serif`), authors, affiliations, uppercase Crimson kicker and clickable DOI. Typography and rules are live HTML text, not baked into the artwork. Do **not** include a numeric KPI strip.
      - **Band 2 — Single Integrated 3:4 Organic Centerpiece:** ONE generated infographic in **3:4 portrait** on warm cream (`#F5F2EB`) that carries the whole article: continuous arrows linking cause → mechanism → outcome, numbered highlight callouts, small icons, **charts integrated inside the artwork** (not a separate panel band), and methodological limits expressed as icons/labels rather than gray boxes. Rules:
          - **MANDATORY auto-crop:** generated art usually arrives with 25%–40% empty cream and a redundant title baked in — detect the content bounding box, crop the empty margins and the duplicated title, leaving ~15 px breathing room.
          - **Seamless fusion:** composite the piece with `mix-blend-mode: multiply` over the same `#F5F2EB` paper so edges disappear and the artwork floats without a rectangular frame.
          - **Placement:** centered at ~136–150 mm width on A4 (preserving true 3:4), zero empty lateral borders.
      - **Band 3 — Editorial 2-Column Summary (original synthesis):** a complete 2-column synthesis covering **every point of the abstract** in the skill's own words. **Never reproduce copyrighted abstract text verbatim** unless the user supplies that text and explicitly requests it. Keep species, genes, statistics and *p*-values exact and italicized.
      - **Band 4 — Provenance Footer:** full citation, PMCID/DOI, and an explicit data-verification line (sources checked, zero fabricated values), on a bottom hairline.

3.  **Mandatory Visual Audit (1 Page, 93–97% Fill, Zero Dead Space):**
      - Confirm exactly **1 A4 page** at **~93%–97% vertical fill**: no empty band between header and artwork, no lateral cream gaps around the 3:4 centerpiece, no stretched vertical gaps in the 2-column block, and no clipped or overlapping text.
      - Verify the paraphrased summary covers all abstract points and that every number, gene and *p*-value matches the source.

## Visual Reference Library (`references/`)

  - `references/References Nature/` (11 curated editorial plates): Real *Nature News & Views* and *Nature Graphics* reference figures demonstrating spotlight bars, warm-cream print mode, proportional stacks, nested streamgraphs, quadrant bubbles, log bubble timelines, developmental phase bands, and confidence-band trajectories.
  - `references/Skill generated examples/` (6 real skill-generated deliverables):
      - `1796771021329.jpg` — W1 3-panel organic Graphical Abstract (`a–c`).
      - `Mouse2HumanAllFiguresNatureFinal600dpi.pdf` — W2 / W3 8-page regenerated manuscript figures at 600 DPI.
      - `FromMicetoHumansCarrosselNatureNewsAndViewsHQ.pdf` — W4 6-slide `4:5` warm-cream PT-BR scientific outreach carousel.
      - `From_Mice_to_Humans_Short_90s_Nature_NewsAndViews.mp4` — W5 90-second `9:16` animated scientific explainer video with narration and dynamic captions.
      - `FromMicetoHumansNatureEditorialDeck.pdf` — W6 15-slide minimalist *Nature* editorial slide deck (EN).
      - `infographic_example_gabriel_2026_nature_style.pdf` — W7 1-page full-article visual literature briefing PDF (Gabriel et al., *Zoonotic Diseases* 2026).

## Visual Verification Checklist

  - [ ] Applied the Claude Code tool mapping (AskUserQuestion, SendUserFile, headless Chrome, macOS `say`) and, for organic art, offered bring-your-own art vs. hand-authored SVG honestly — never blocked on repository access.
  - [ ] Presented all clarifying/definition questions using **interactive clickable options** whenever supported by the interface (or ultra-short 1-keystroke coded options with a marked default in plain chat).
  - [ ] Asked the mandatory first-interaction editability question (E1 non-editable only [Recommended] vs. E2 *Nature*-style PNG first + Canva-ready layered `.pdf`) before generating any static figure, poster, or carousel when unspecified (and skipped when editability was already specified).
  - [ ] **VERY IMPORTANT:** Whenever the user asked to make any **poster, slide, carousel, video, briefing, or graphical abstract** editable for Canva, **generated/locked the *Nature*-style PNG first**, **isolated 100% of icons and mini-icons into high-DPI transparent PNGs** (continuous soft alpha + background de-fringing + 4× Lanczos / 600 DPI; **never** blotchy K-means auto-tracing and **never** replacing approved PNG art with crude redraws), and **layered them into an editable `.pdf`** for Canva (without defaulting to `.pptx`).
  - [ ] Asked the W3 chart-choice question (candidate sheet *(Recommended)* vs. a `C1–C9` code named directly) when the user had not already supplied a chart idiom.
  - [ ] Chart candidate sheets were rendered from the real table at 300 DPI (4–6 panels, `2×3`), with zero fabricated data and the best fit marked `(Recommended)`.
  - [ ] Every W3 delivery included the chart **plus runnable Python and R snippets with the data embedded inline**, both faithful to the rendered figure and executable as pasted.
  - [ ] Offered 2–3 alternative idioms for the same data after delivery, regenerating without repeating the intake.
  - [ ] New Graphical Abstracts default to organic *Nature News & Views* scientific illustrations (no boxed cards, no watermark) and **no brand/credit appears on or inside any deliverable** — no stamp on artwork, no logo, no overlay on video frames, slides, carousels, posters or briefings; editorial framing stays in a separate band and never spells the journal name.
  - [ ] Outreach carousels use `4:5` portrait, warm cream (`#F5F2EB`), unified 6-slide narrative arc, crisp local-language accents, and a ready-to-paste companion caption.
  - [ ] Hybrid animated explainer videos (`9:16` Shorts or `16:9` long-form): ran the **pre-script clickable checklist** (format, language, tone, narration speed `0.95×` default, `@handle`, author photo, journal header, CTA scene) and got script approval first; applied the **hybrid architecture** — mechanistic scenes on a minimalist stage (80%+ cream, zero boxes, 1–3 word labels, functional physics: gliding tracks, golden tags docking, scanning beams with ✕/✓, dashed cleavage, noise washing) mixing vector schematics with isolated organic *Nature* PNGs, plus study/results scenes with journal header print + first-author portrait and **always-animated charts**; used **didactic pacing** (`atempo 0.95` technical / `1.0` light outreach, micro-pauses `0.35–0.40 s`, breath `0.45–0.50 s`) and **~0.35 s cross-fades**; placed editorial chrome (journal/year left, `editing: @handle` right) and navy/crimson captions at the **top**; triggered HyperFrames (`hyperframes check --json` → `hyperframes render`, `data-composition-id` on every host, hard blur-free shadows); kept **Scene 1 fully composed at t=0** and **no idle wiggle**; ended with the numbered CTA finale; and audited keyframes including **1-to-1 spatial/color alignment between charts and legends**.
  - [ ] Minimalist *Nature* slide decks use zero rounded beige boxes and zero generic bullets, hairline magazine grids, `Georgia` + `Arial`, custom 600 DPI *Nature* charts, seamlessly blended illustrations, 0 validation errors, `.pptx` + `.pdf` delivery, and a post-delivery Canva `.pdf` layering option.
  - [ ] Posters & 1-page visual literature briefings follow the hybrid 4-band layout: live HTML masthead (no KPI strip) → single auto-cropped 3:4 organic infographic fused with `mix-blend-mode: multiply` → 2-column **original synthesis** of the abstract → provenance footer with full citation, PMCID/DOI and data verification.
  - [ ] **1 page at 93–97% fill, zero dead space:** verified no empty band under the header, no lateral cream gaps around the 3:4 centerpiece, no stretched gaps in the 2-column block, and no verbatim copyrighted abstract text (unless the user supplied it and asked for it).
  - [ ] Palette uses Deep Nature Crimson (`#B81D24`) + Sky-to-Navy Blue (`#4BA1D4` → `#0072B2` → `#0F2B4C`) + cool greys, plus warm gold/ochre `#D4A359` (stroke `#8C6426`) only for molecular tags/seals/arcs in mechanistic schematics — no orange unless requested.
  - [ ] Species names, gene symbols, and *P*-values are italicized cleanly, with zero overlapping labels.
