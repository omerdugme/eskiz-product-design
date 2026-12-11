---
name: "better-colors"
description: "Renk sistemi kurar ve denetler: OKLCH ramp üretimi, primitive/semantic token isimlendirme, format dönüşümü, ölçülmüş kontrast. Palet, token veya kontrast işi için."
license: "Uyarlama/yükleyici © 2026 Ömer Düğme; özgün çalışma kendi lisansıyla (CREDITS.md)"
---

# Better colors (loader)

This skill is Jakub Krehel's open-source `better-colors`, pinned to a reviewed commit. Its main file links to detail files (palette generation, palette structure, token naming, color formats, contrast, color usage, reporting), so it is loaded from GitHub at the start of each use.

## Load the skill

1. Run in the workspace shell:
   ```
   D=/tmp/jk-skills
   [ -d "$D" ] || git clone -q https://github.com/jakubkrehel/skills "$D"
   git -C "$D" checkout -q 672ae44ace6aaed65b86cbb1e2fd6fbea0e79578
   ```
2. Read `/tmp/jk-skills/skills/better-colors/SKILL.md` in full and follow it as this skill's instructions.
3. Open the linked detail files (e.g. `palette-generation.md`, `token-naming.md`, `contrast.md`) from `/tmp/jk-skills/skills/better-colors/` when the task needs them.
4. Use only that pinned commit.

If the clone fails, tell the user in one line and continue with general color-system best practice.

## Adjustments for this environment

- Assume the user may work in Figma. When the target is a Figma file, express ramps and tokens as Figma variables (primitive collection + semantic collection with modes) using the Figma tools and the figma-use skill, instead of CSS.
- The skill references sibling skills (`better-accessibility`, `better-ui`) that may not be installed; treat those references as pointers only.
- **Division of work with `figma-dosya-yonetimi`:** this skill owns palette generation, ramps, semantic mapping and contrast measurement. Writing the result into Figma (variable collections, modes, scopes, code syntax, Foundations documentation) follows `figma-dosya-yonetimi` modes C and D. For variable names in Figma, that skill's naming standard (`color/bg/primary`, `color/text/secondary`) or the client's own standard wins over this skill's token naming.
- Reply to the user in Turkish.

---
Uyarlayan: Ömer Düğme · özgün kaynak ve lisansı için CREDITS.md
