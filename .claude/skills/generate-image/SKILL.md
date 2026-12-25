---
name: generate-image
description: Generates images for this deck's slides via the media:generate-image skill, in the WAWTech light palette, and places them where the build can import them. Use when asked to create, generate, or design images for slides, presentations, or visual content.
allowed-tools: Skill, Read, Write, Edit, Bash(cp:*), Bash(mv:*), Bash(ls:*)
---

# Image generation for slides

1. **Generate** with the shared skill: `Skill(media:generate-image)`. Follow its workflow. Ask for this
   deck's look, not a dark terminal: light paper `#fdfdfb`, deep purple `#3f078d`, accents magenta
   `#fc00ab` and mint `#02feb9` as areas rather than text. The palette's source is
   `src/design-system/tokens.css`. All labels in English.
2. **Place it in `src/assets/<topic>/`** and import it from the slide
   (`import img from '../assets/<topic>/<name>.png'`), so it is preloaded and gets the right URL on
   Pages. Never `src/assets/generated/`: it is gitignored, so the import works here and fails in CI.
3. **Keep the prompt** in the header comment of the slide that uses the image, so it can be regenerated.

Don't compress by hand; `vite-plugin-imagemin` does it at build time.
