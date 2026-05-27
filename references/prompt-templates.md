# Prompt Templates

Use these as compact prompt skeletons for `imagegen`. Replace bracketed fields and keep exact Chinese copy when required.

## Universal Main-Image Prompt

```text
Use case: ads-marketing
Asset type: Pinduoduo fresh produce ecommerce main image, square 1:1
Input images: Product reference image is [role/scene]. Logo reference image is the anti-theft brand watermark.
Primary request: Generate one finished Pinduoduo-style main image for [product name] based on the product reference.
Scene/backdrop: [real scene], no pure solid background.
Subject: [fresh produce details], abundant quantity, natural texture, visible freshness cues.
Style/medium: photorealistic commercial fresh produce poster, high-conversion Chinese ecommerce style, vivid but believable.
Composition/framing: square 1:1, product occupies 60-70% of the image. Main title at upper-left, selling-point label beneath, guarantee badge at upper-right, bottom benefit strip, clean corner for logo watermark.
Lighting/mood: bright natural/commercial light, appetizing highlights, trustworthy and fresh.
Color palette: product colors as hero; natural scene colors; Pinduoduo red and warm yellow for sales text.
Text (verbatim, Chinese only): Main headline "[headline]". Subheadline "[core selling point]". Badge "[guarantee]". Bottom strip "[benefit strip]".
Logo watermark: Add the provided logo as a small anti-theft watermark in the lower-right corner above the bottom strip. Remove background/glow if needed, keep Chinese wordmark, semi-transparent 55-70%, thin white outline for readability. Do not include unrelated English text.
Typography: bold rounded Chinese sans-serif, clear hierarchy, comfortable line spacing.
Constraints: no platform logos, no old watermarks, no fake brand names, no extra tiny text, no misspelled Chinese, no pure-color background, no plastic-looking produce.
```

## Scene Hooks

### Plate/Table

Use for product references showing a plate, bowl, cutting board, breakfast table, or home snack setting.

Core emotion: family-friendly, clean, ready to eat, snackable.

Useful additions: white ceramic plate, breakfast drink, soft table textile, one cut fruit, a few scattered pieces in front.

### Washing/Sink

Use for references showing hands washing produce, water streams, draining baskets, or kitchen sinks.

Core emotion: clean, fresh, trustworthy, wash-and-eat.

Useful additions: faucet stream, water droplets, cream basket, crisp reflections, label such as `洗净即食` only if appropriate.

### Basket/Farm

Use for references showing baskets, farms, orchards, greenhouses, vines, or hand-picked produce.

Core emotion: 产地直发, freshly harvested, authentic source.

Useful additions: woven basket, greenhouse blur, fruit vines, hand holding basket, label such as `产地直发` or `现摘现发`.

### Package/Unboxing

Use for references showing boxes, foam nets, delivery packaging, scale/weight, or opened parcels.

Core emotion: full weight, intact delivery, reliable after-sales.

Useful additions: open carton, protective packaging, weight callout, `坏果包赔`, `顺丰包邮`.

## Copy Library

Colorful cherry tomatoes:

```text
七彩小番茄
5-7色混搭  一口爆汁
坏果包赔
现摘现发｜顺丰包邮｜酸甜多汁
```

Generic produce pattern:

```text
[产品名]
[数量/规格/品种]  [核心口感或新鲜卖点]
[保障承诺]
[产地/发货]｜[物流/售后]｜[口感/品质]
```
