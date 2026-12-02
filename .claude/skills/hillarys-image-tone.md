# Hillarys Image Tone Guide

Version 2 · 2 December 2026. **Neutral by default, varied on purpose.** Replaces the earlier warm version.

---

## 1. The tone

True whites, real blacks, honest fabric colour, believable daylight. A Hillarys image is recognised by the real
product, real drape, credible Indian home, layout and type, not by a tint.

- **Ecru, Vermillion and Midnight belong to layout.** They are never a wash, overlay or split tone on a photograph.
- **Fabric colour outranks mood.** If a grade moves the fabric away from its swatch, the grade is wrong.
- **Variety is a requirement.** Choose a look from §4; never put one preset on a whole set.
- Clear, calm, tactile and lived in. Never clinical, never faded, never HDR.

## 2. Parameters

| Control | Target |
|---|---|
| White balance | Neutral, measured on a white or grey patch in the room. No creative warm shift |
| Tint | 0 unless correcting a real green or magenta cast |
| Highlights | Detail kept; white stays white |
| Shadows | Open enough to read, not lifted to grey |
| Blacks | Real black somewhere in the frame. No faded floor |
| Contrast | Natural. Follow the look, not a house preset |
| Saturation, vibrance | 0. Do not mute blues and greens |
| Skin | Natural for the person and the light |
| Split toning, overlay, grain | None |
| Mixed light | Allowed: cool window and warmer lamp may both show |

## 3. Scripts

### Finish (Sharp.js)

No tint, overlay, gamma lift, hue turn or desaturation. With a neutral patch it corrects white balance; without one it leaves
colour alone and only sharpens. Corrections are limited to ±12% a channel: a picture needing more should be regenerated or
graded by hand. Tested 2 December 2026 on one strongly warm image (b* 21.0 to 8.2); the white wall came back slightly cool, so always look at the
result as well as the number).

```javascript
const sharp = require('sharp');

// neutralPatch: {left, top, width, height} over something truly white or grey
// in the room (wall, ceiling, card). Never over fabric. Omit it to leave colour alone.
async function finishNeutral(inputPath, outputPath, neutralPatch) {
  const base = await sharp(inputPath).rotate().removeAlpha().toColourspace('srgb').toBuffer();
  let img = sharp(base);
  if (neutralPatch) {
    const patch = await sharp(base).extract(neutralPatch).toBuffer();
    const { channels } = await sharp(patch).stats();
    const [r, g, b] = channels.slice(0, 3).map(c => c.mean);
    const limit = x => Math.min(1.12, Math.max(0.88, x)); // beyond this, regenerate
    img = img.linear([limit(g / r), 1, limit(g / b)], [0, 0, 0]);
  }
  await img
    .sharpen({ sigma: 0.8, m1: 0.5, m2: 0.3 })
    .withIccProfile('srgb')
    .jpeg({ quality: 92, chromaSubsampling: '4:4:4' })
    .toFile(outputPath);
}
```

### Tint check (Python, Pillow)

```python
import sys
from PIL import Image

def light_b(path):
    im = Image.open(path).convert("RGB").resize((120, 120)).convert("LAB")
    px = im.load()
    v = [px[x, y][2] - 128 for x in range(120) for y in range(120) if px[x, y][0] > 140]
    return sum(v) / len(v) if v else None

for p in sys.argv[1:]:
    b = light_b(p)
    if b is None:
        print(f"CHECK   no light tones  {p}"); continue
    verdict = "PASS" if -4 <= b <= 8 else "REVIEW" if 8 < b <= 12 else "REJECT"
    print(f"{verdict:8}{b:6.1f}  {p}")
```

| b* of light tones | Result |
|---|---|
| 2 to 8 | Pass: the range of professional window-covering photography |
| −4 to 2 | Pass for a cool look; check it is not cold |
| 8 to 12 | Review: warm wood or cloth only, at most two in six |
| above 12, or below −4 | Reject or regrade |

Also: black (1st-percentile L*) 3 to 12, white (99th) 92 to 98, brightest tenth b* −2 to 4.

For reference, Ecru `#FEF3DF` itself reads 11. Thresholds set from 191 professional pictures.

## 4. Looks to rotate

| Look | Light | Palette in the room | Camera | Best for |
|---|---|---|---|---|
| **1 Clear Morning** | Crisp side daylight, defined shadows | White wall, pale timber, one saturated cushion or plant | 28 mm, straight-on | Sheers, zebra, everyday hero |
| **2 Monsoon** | Grey-green overcast, wet foliage outside | Grey plaster, deep green, dark timber | 35 mm, window centred | Cellular, layered curtains |
| **3 Gallery White** | Even north light, near shadowless | White, black lines, one block of fabric colour | 35 mm, strict symmetry | Roller, vertical, launches |
| **4 Deep Colour** | Directional window light, rich shadow | Painted wall: bottle green, ink, oxblood or aubergine | 50 mm, close crop | Velvet, embroidered |
| **5 City High-rise** | Blue hour outside, 3000 K lamps inside | Charcoal, concrete, steel, glass | 24 mm, two-point | Motorised, blackout |
| **6 Courtyard India** | Hard noon sun with pattern shadow | Lime plaster, red oxide or patterned tile, indigo | 35 mm, strong diagonal | Printed, block print |
| **7 Material Macro** | Raking side light | The fabric fills the frame | 100 mm, f/5.6 | Weave, hem, swatches |
| **8 Graphic** | Hard studio light, crisp shadow | One flat colour ground, one product | 50 mm, top-down or straight | Ads, carousels, education |

Accent: one Vermillion object per set, not per image. Colour comes from fabric and wall, never from a
wash over the picture. Ecru is a layout ground, never a tint or grade on a photograph.

## 5. Variety grid (every set of six or more)

1. No look used more than twice in six images, and at most two with warm light.
2. At least one cool or overcast, one deep or dark, one strong-colour image.
3. At least three home styles, three crops and three times of day.
4. No fabric repeated across rooms; no prop repeated across the set. Olive branch, jute rug, cane chair
   and boucle chair are on a rest list.
5. View the set as thumbnails. If two images are hard to tell apart, change the two most alike.

Home styles to rotate: Bengaluru apartment, Delhi builder floor with terrazzo, Mumbai sea-facing flat,
Chettinad courtyard, Goan villa, Kolkata colonial flat, Japandi, maximalist, mid-century, industrial loft,
child's room, home office, restaurant or clinic.

## 6. Prompts

### Correct a real photo

```
Edit image 1. Change only exposure and colour rendering: neutral daylight white balance, walls clean
white, real blacks, natural contrast, true-to-life colour. Keep the fabric colour exactly as in image 2
(swatch). Keep geometry, objects, crop, texture and light direction unchanged. Add nothing.
```

Without a swatch, remove that sentence, name the fabric colour in words, and compare by eye afterwards.

### Remove an old warm tint

```
Edit image 1. Remove the cream and yellow cast. Walls clean white, real blacks, natural contrast.
Keep the fabric colour exactly as in image 2. Keep geometry, objects, crop and light direction unchanged.
```

### Generate

Paste this base, then add one look from §4, the composition and the subject:

```
Daylight from the [left / right / facing] window only, [overcast / low sun], landing on [place];
all shadows agree; lamps off. The window is a little brighter than the wall beside it, with detail
still in the cloth. The ceiling and [one named object] are plain white; [wall] is [literal colour];
the darkest corner is properly dark. Matte, tactile materials, deep focus, natural contrast.
An unfiltered interior photograph.
```

Words to leave out unless the look needs them: warm, creamy, golden hour, glow, cosy, pastel, muted, faded, beige, sand, ochre, film fade.

## 7. Lightroom

| Slider | Value |
|---|---|
| Temperature, Tint | Eyedropper on a neutral patch |
| Exposure | To taste, highlights protected |
| Contrast, Clarity | 0 to +5 |
| Highlights / Shadows | −10 / +10 at most, to recover detail |
| Whites / Blacks | Set with clipping preview; blacks reach 0 somewhere |
| Vibrance, Saturation | 0 |
| HSL | Only to match a swatch |
| Tone curve, Split toning | Linear, none |
| Sharpening | 30 to 40, radius 1.0, masking 60 to 70 |

## 8. By image type

| Type | Note |
|---|---|
| People in rooms | Balance on the room, then check skin. No glow |
| Fabric close-up | Match the swatch; keep contrast so weave shows |
| Empty room | Walls read white unless painted |
| Office, commercial | Neutral, crisp |
| Install and WhatsApp photos | Straighten, balance, recover highlights, stop there |
| Tungsten or flash | Correct most of the cast; keep a little if a lamp is in frame |
| Golden hour | Leave it only if that is the chosen look |

## 9. Checklist

- [ ] White reads white, black reads black
- [ ] Fabric matches the swatch
- [ ] Tint check run
- [ ] Look named, and different from the last two
- [ ] Set passes the variety grid at thumbnail size
- [ ] No overlay, fade, vignette or grain
- [ ] Weave visible at 100%
