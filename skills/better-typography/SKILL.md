---
name: "better-typography"
description: "Tipografiyi kurar ve denetler: type scale, satır aralığı ve ölçü, font seçimi/yükleme, OpenType özellikleri, satır kırma, kısaltma ve noktalama. Tip sistemi veya metin görünümü işi için."
license: "Uyarlama/yükleyici © 2026 Ömer Düğme; özgün çalışma kendi lisansıyla (CREDITS.md)"
---

# Better typography (loader)

This skill is Jakub Krehel's open-source `better-typography`, pinned to a reviewed commit. Its main file links to detail files (choosing fonts, spacing and sizing, wrapping and punctuation, variable fonts and OpenType, details and accessibility, CSS cheat sheet, reporting), so it is loaded from GitHub at the start of each use.

## Load the skill

1. Run in the workspace shell:
   ```
   D=/tmp/jk-skills
   [ -d "$D" ] || git clone -q https://github.com/jakubkrehel/skills "$D"
   git -C "$D" checkout -q 672ae44ace6aaed65b86cbb1e2fd6fbea0e79578
   ```
2. Read `/tmp/jk-skills/skills/better-typography/SKILL.md` in full and follow it as this skill's instructions.
3. Open the linked detail files from `/tmp/jk-skills/skills/better-typography/` when the task needs them.
4. Use only that pinned commit.

If the clone fails, tell the user in one line and continue with general typography best practice.

## Adjustments for this environment

- Assume the user may work in Figma. When the target is a Figma file, express the type scale as Figma text styles / variables using the Figma tools and the figma-use skill, instead of CSS.
- Turkish text matters: check that chosen fonts cover Turkish characters (ğ, ş, ı, İ, ç, ö, ü) and that casing rules (i/İ, ı/I) are handled.
- The skill references sibling skills (`better-writing`, `better-accessibility`, `better-colors`, `better-layout`) that may not be installed; treat those references as pointers only.
- Reply to the user in Turkish.

---
Uyarlayan: Ömer Düğme · özgün kaynak ve lisansı için CREDITS.md
