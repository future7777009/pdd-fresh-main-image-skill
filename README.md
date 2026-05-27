# pdd-fresh-main-image

Codex skill for creating Pinduoduo-style fresh produce ecommerce main images from product reference photos.

## What It Does

This skill helps Codex:

- Analyze fresh produce reference images.
- Search comparable Pinduoduo/ecommerce visual styles when requested.
- Reverse-engineer a six-module visual style system.
- Generate one 1:1 ecommerce main image per product reference.
- Add a brand/logo anti-theft watermark when a logo is provided.
- Produce Chinese high-conversion produce poster prompts for image generation.

## Install

Clone this repository into your Codex skills folder:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/YOUR_GITHUB_USERNAME/pdd-fresh-main-image-skill.git ~/.codex/skills/pdd-fresh-main-image
```

Restart Codex, then invoke it with:

```text
[$pdd-fresh-main-image](~/.codex/skills/pdd-fresh-main-image/SKILL.md)
```

Example prompt:

```text
[$pdd-fresh-main-image](~/.codex/skills/pdd-fresh-main-image/SKILL.md)
帮我把这些番茄参考图做成拼多多生鲜主图，每张图生成一张，并加上我的防盗 logo。
```

## Files

- `SKILL.md`: Main workflow and triggering instructions.
- `references/prompt-templates.md`: Reusable image-generation prompt templates.
- `agents/openai.yaml`: Codex UI metadata.
