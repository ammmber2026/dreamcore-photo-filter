# Dreamcore Photo Filter · 梦核滤镜

[简体中文](./README.md)　·　**English**

**Give a photo you took today the colors of a half-remembered afternoon.**

A hint of teal in the trees, lilac on the horizon, a soft halo around a light in the snow. The six comparisons below use the same **41 settings** in daylight, at dusk and after dark.

[Quickstart](#quickstart)　·　[Six comparisons](#before--after)　·　[All settings](./SKILL.md)　·　[Lightroom guide](#lightroom-guide)

## Quickstart

### Install in Codex

With Node.js 22.20 or later and Git installed, open a terminal in your project folder and run this command.

```bash
npx skills add ammmber2026/dreamcore-photo-filter --skill dreamcore-photo-filter -a codex -y
```

Start a new chat in that project, attach a photo and paste this request.

```text
Use $dreamcore-photo-filter to edit this photo. Keep the composition and aspect ratio. Adjust only light, color and grain. Return the edited photo.
```

The command installs the settings in the current project. Your agent needs image editing support to apply them. For another agent, omit `-a codex -y` and choose your tool when prompted.

<details>
<summary><strong>Skip installation · Copy all 41 settings into an AI photo editor</strong></summary>

Attach a photo and paste this entire block into the editor.

```text
Apply this Dreamcore grade to the attached photo. Return one photo at the original aspect ratio.
Preserve the framing, people, objects and lettering. Adjust only light, color and texture.
Lift the shadows, add a lilac tint to the highlights and keep the film grain fine.

Light    Exposure +0.60, contrast -30, highlights -54, shadows +34, whites +13, blacks +78
Color    Relative temperature -8, tint +5, vibrance +46, saturation +49
Effects  Texture 0, clarity -57, dehaze -22, vignette 0, grain 72
Color mix (hue, saturation, luminance)
Red       +5    -9     0
Orange   +13   -13     0
Yellow    -6    +6    -9
Green      0   +26     0
Aqua     +10   +14     0
Blue       0   -13   +11
Purple     0   +15     0
Magenta  +18    -3     0
Highlight grading  Hue 286, saturation 19
```

</details>

## Before / After

### 01　Miami · After sunset

| Before | After · Dreamcore |
| :---: | :---: |
| ![A backlit red and white lifeguard tower on the beach at sunset](./miami-before.jpg) | ![A pink and lilac sky behind the tower, with detail in the shaded side](./miami-after.jpg) |

Look at the window at the top of the tower. The sunset stays warm while the shadows on the railings and sand pick up a cool violet tint.

### 02　Jeju Island · Afternoon in the meadow

| Before | After · Dreamcore |
| :---: | :---: |
| ![A lone tree in a sunlit field, with dark woods behind it](./jeju-before.jpg) | ![Bright yellow-green grass and a teal haze softening the distant woods](./jeju-after.jpg) |

Follow the shadow under the tree toward the woods. The grass brightens in the foreground and the distant treetops soften into a thin teal haze.

### 03　Seaside · The red vending machine

| Before | After · Dreamcore |
| :---: | :---: |
| ![A red vending machine in the grass by the sea at dusk](./coast-before.jpg) | ![A pink band above the water and yellow-green grass lit by the red machine](./coast-after.jpg) |

A strip of violet separates the sky from the deep blue water. Against those two blues, the red machine draws the eye straight to the shore.

### 04　Snowdrifts · A pool of warm light

| Before | After · Dreamcore |
| :---: | :---: |
| ![A white vending machine capped with snow between two buildings](./snow-before.jpg) | ![Lilac snow and a peach glow spilling from the vending machine](./snow-after.jpg) |

This time, look at the snow below the machine. The light turns peach near the display and fades into the blue of the sky farther out.

### 05　Roadside motel · Half moon

| Before | After · Dreamcore |
| :---: | :---: |
| ![A half moon above a motel sign and a snow-covered van](./motel-before.jpg) | ![A warm orange sign against violet dusk and pink snowbanks](./motel-after.jpg) |

The pink just above the roof on the right fades into blue as you look up. The snowbanks catch the same pink, with darker ridges still visible in the shade.

### 06　Corner store · Snow after dark

| Before | After · Dreamcore |
| :---: | :---: |
| ![Windblown snow outside a corner store by a red traffic light](./lawson-before.jpg) | ![A blue shop sign and warm windows light the falling snow against a deep blue sky](./lawson-after.jpg) |

The falling snow leaves lilac streaks above the blue sign. Below it, light from the windows and headlights spreads across the street.

> All six After images are AI edits guided by the same settings. Small details such as lettering and snowflakes may change. Results in Lightroom depend on the starting exposure and white balance.

## Lightroom guide

Open the [full settings table](./SKILL.md) and adjust each group in order. These are good places to check your progress.

| Step | Key settings | What to look for |
| --- | --- | --- |
| 1 · Light | Highlights −54, Shadows +34, Blacks +78 | Texture in bright areas and detail in backlit subjects |
| 2 · Color | Vibrance +46, Saturation +49 | Richer color with natural reds and skin tones |
| 3 · Diffusion | Clarity −57, Dehaze −22 | A softer background with a readable silhouette |
| 4 · Color mix | Green saturation +26, Blue luminance +11 | Separation between grass and sky |
| 5 · Grading | Highlight hue 286, saturation 19 | A trace of lilac on the brightest edges |
| 6 · Grain | Grain 72 | Check the sky and skin at 100% zoom |

**Too hazy?** Move Dehaze from −22 toward zero, then reduce Blacks from +78. **Skin too red?** Lower overall saturation before adjusting orange separately.

Temperature −8 applies to relative sliders. If your editor displays Kelvin, start from the photo’s white balance and move slightly cooler. Enter the values manually in Lightroom. The settings table cannot be imported as an XMP preset.

---

Photography for examples 01–02　[**Tetiana Sapon** · Miami](https://unsplash.com/photos/red-and-white-lifeguard-tower-on-a-beach-at-sunset-uT1UNHbd7UA)　/　[**IRa Kang** · Jeju Island](https://unsplash.com/photos/a-lone-tree-stands-in-a-green-meadow-OFDraN5xJ1o)　·　[Unsplash License](https://unsplash.com/license)
