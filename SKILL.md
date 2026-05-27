---
name: pdd-fresh-main-image
description: Create Pinduoduo-style fresh produce ecommerce main images from product reference photos. Use when the user asks to analyze fresh produce references, search comparable Pinduoduo/ecommerce main-image styles, reverse-engineer a six-module visual style system, generate one main image per product reference, add a brand/logo anti-theft watermark, or produce Chinese high-conversion produce poster prompts for imagegen.
---

# Pinduoduo Fresh Main Image

## Overview

Turn fresh produce reference photos into Pinduoduo-ready main-image concepts and generated images. Use this with the `imagegen` skill when the user wants actual raster outputs.

The standard workflow is:

1. Inspect all provided product references and any logo/watermark reference.
2. If the user asks to browse or compare current ecommerce style, search the web for the product/category and cite useful sources in the written analysis.
3. Reverse-engineer the product-specific visual style system using the six fixed modules below.
4. Generate one 1:1 ecommerce main image per product reference unless the user asks otherwise.
5. Add the provided logo as a subtle anti-theft watermark on every generated main image.

## Input Roles

Label images explicitly before prompting image generation:

- Product reference: the produce, packaging, scene, angle, texture, freshness cues, and any useful composition.
- Logo watermark reference: the brand/logo image to add as a visible anti-theft mark.
- Style reference: optional ecommerce poster examples whose layout/color/copy style should be borrowed but not copied.

If a logo image has a background, instruct imagegen to remove or simplify the background during compositing. Do not include unrelated English romanization, platform marks, creator watermarks, or old reference watermarks unless the user explicitly asks.

## Six-Module Style System

When the user asks for a visual style system, output exactly these six modules, in this order:

1. **整体调性**  
   Define the purchase emotion and platform logic. For Pinduoduo fresh produce, bias toward bright, direct, trustworthy, affordable, and appetizing. Avoid pure premium/editorial photography when it weakens conversion.

2. **画面质感**  
   Specify real produce texture: glossy skin, water droplets, fruit stems, natural size differences, visible abundance, package/plate/basket realism, and no plastic fruit. Include scene empathy such as breakfast table, kitchen washing, orchard/greenhouse, family snack, or delivery unpacking.

3. **布光逻辑**  
   Use bright natural or clean commercial light. Default to soft upper-left key light, light fill, clear fruit highlights, and contact shadows. Avoid dark luxury style unless the product reference clearly requires it.

4. **色彩体系**  
   Use product colors first. For colorful tomatoes, prioritize red, orange, yellow, pale yellow, green, deep purple/black, and fresh leaf green. Use Pinduoduo red and warm yellow only for conversion labels and bottom strips.

5. **字体规范**  
   Use bold rounded Chinese sans-serif. Keep font count low. State hierarchy: main headline largest, core selling point second, guarantee/benefit labels third. Keep line spacing comfortable and copy short enough for phone-screen scanning.

6. **构图规范**  
   Use 1:1 square main image. Product should occupy about 60-70% of the canvas. Place headline near top/left, guarantee badge near top/right, benefits near bottom, and watermark in a clean corner without covering product or selling points.

## Pinduoduo Produce Defaults

Default title/copy for colorful cherry tomatoes:

- Main headline: `七彩小番茄`
- Core selling point: `5-7色混搭  一口爆汁`
- Guarantee badge: `坏果包赔`
- Bottom strip: `现摘现发｜顺丰包邮｜酸甜多汁`

Adapt copy to the product if the user provides a different item. Keep the same copy structure:

- Product name
- One core visual selling point
- One trust guarantee
- Three short benefits in a bottom strip

Use Chinese text only unless the user asks for another language.

## Generation Workflow

For each product reference:

1. Choose one scene hook from the reference:
   - Plate/table: family snack, breakfast, clean lifestyle.
   - Washing/sink: clean, ready-to-eat, fresh water,安心.
   - Basket/farm: origin harvest, 现摘现发, 产地直发.
   - Package/unboxing: delivery trust, full weight, intact arrival.
2. Convert the scene into a Pinduoduo poster, not a plain product photo.
3. Use the exact selected copy and specify typography placement.
4. Add the logo watermark:
   - Place in lower-right by default, above the bottom strip.
   - Use about 55-70% opacity.
   - Add a thin white outline or subtle shadow for readability.
   - Keep it smaller than selling points and avoid covering the hero produce.
5. Generate one image per product reference with `imagegen`.
6. If text is wrong, run one targeted edit that only fixes the text or watermark.

Use `references/prompt-templates.md` for reusable prompt skeletons and scene-specific patterns.

## Quality Checks

Before finalizing, check:

- Product category is immediately recognizable at thumbnail size.
- Main headline and core selling point are legible.
- The watermark is visible but not dominant.
- The image has a real scene, not a pure solid background.
- Produce looks edible and natural, not plastic or over-smoothed.
- There are no old platform watermarks, creator IDs, fake brands, or misspelled Chinese.

## Reporting

When done, summarize:

- How many images were generated.
- Which scene hook each image used.
- Whether the provided logo was used as an anti-theft watermark.
- Any source links used for current ecommerce/platform style research.
