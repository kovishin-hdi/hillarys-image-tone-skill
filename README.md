# Hillarys Image Tone AI

**Turning usable images into Hillarys-ready visuals.**

---

## What it is

A reusable AI editing instruction system that packages the Hillarys visual identity into a portable, consistent set of rules — so any AI tool, editor, or developer can take a raw image and make it look like it belongs on the Hillarys feed.

The core file is **`Hillarys-Image-Tone-Guide.md`** — a standalone markdown specification you can upload to ChatGPT, Claude, Gemini, or any AI agent. It contains everything needed to colour-grade and tone-match images to the Hillarys Curtains & Blinds brand.

---

## Why it exists

Hillarys has images. Not all are brand-ready.

- Many images come from phones, WhatsApp groups, installers, consultants, or customer homes.
- The content may be useful, but the light is often off-colour, harsh, dark or inconsistent.
- Rejecting these images reduces content volume and creates unnecessary dependency on professional shoots.

**This skill solves that.** It upgrades what already exists — applying Hillarys visual identity quickly and consistently, converting average usable images into stronger organic assets, and increasing the usable content bank without increasing shoot cost.

---

## What the tone looks like

Neutral. Clear. Tactile. Varied. *(Version 2, 2 December 2026. The warm version is archived.)*

- True whites and real blacks, natural contrast
- Honest fabric colour, matched to the swatch
- No cream tint, fade, split tone or Ecru wash
- Eight looks to rotate, so a set never looks like one picture repeated

---

## What's inside

```
hillarys-image-tone-skill/
│
├── Hillarys-Image-Tone-Guide.md    ← The portable tone spec (use anywhere)
├── CLAUDE.md                        ← Project instructions for Claude Code
├── README.md                        ← You are here
│
└── .claude/
    └── skills/
        └── hillarys-image-tone.md   ← Same spec, loaded as a Claude skill
```

### The Guide covers:

| Section | What it gives you |
|---------|-------------------|
| **Tone and parameters** | What neutral means, control by control |
| **Scripts** | Sharp.js finish and the tint check |
| **Looks and variety grid** | Eight looks, and the rule for mixing them |
| **Prompts** | Correct, remove a warm tint, generate |
| **Lightroom, image types, checklist** | Hand-editing values and sign-off |

---

## How to use it

### With any AI agent (ChatGPT, Claude, Gemini, etc.)
1. Download **`Hillarys-Image-Tone-Guide.md`** from this repo
2. Upload it as context/instructions alongside your raw image
3. Ask the AI to edit the image following the guide
4. Section 6 has ready-to-use prompts

### With Claude Code (as a skill)
The `.claude/skills/hillarys-image-tone.md` file is automatically loaded when Claude Code works in this repo — no upload needed.

### With Sharp.js (programmatic)
Copy the functions from Section 3 of the guide. Run them against any image directory for automated batch processing.

### With Lightroom / manual editing
Section 7 has the slider values.

---

## How the workflow runs

1. **Collect** — Bring in raw images from installs, customer homes, consultants, site visits, BTS captures, or WhatsApp drops.
2. **Select** — Choose images with a usable moment, angle, product, room, or story. The source image must still have content value.
3. **Apply Skill** — Run the Hillarys Image Tone instruction set to balance whites, restore real blacks and match fabric colour.
4. **Review** — Check whether the edited image looks neutral, natural and true to the fabric, and is usable — not fake, over-filtered, or campaign-heavy.
5. **Deploy** — Use the output for organic posts, Reel covers, Stories, project highlights, before-after content, or visual content banks.

---

## What it improves

- **Consistent quality** across organic content, with varied looks
- **Content volume** — more images become usable
- **Speed** — seconds per image instead of hours
- **Brand alignment** — every image shows the product truthfully
- **Cost efficiency** — reduces dependency on professional shoots for everyday content

---

## What it does not do

| Boundary | Detail |
|----------|--------|
| **Not a shoot replacement** | Campaign visuals, catalogues, print assets, website hero images, and major brand films still need higher production control. |
| **Not a miracle fix** | It can improve tone and brand fit, but cannot fully rescue poor framing, low resolution, bad composition, or irrelevant content. |
| **Not 10/10 output** | This is a 5-to-7 system. The purpose is practical uplift at scale — not turning every image into a final campaign masterpiece. |

---

## Built for

Hillarys Curtains & Blinds — India market, organic content pipeline.

Part of the **Hillarys AI Content Engine**.

---

*Maintained by the Hillarys marketing team.*
