---
name: "diagram-design"
description: "Editoryal, markaya uygun diyagramlar (akış, journey, service blueprint, timeline, quadrant, Sankey, Gantt vb. 54 tip) üretir; tek HTML/SVG/PNG çıktı. Yayınlanacak/sunulacak diyagramlar için."
license: "Uyarlama/yükleyici © 2026 Ömer Düğme; özgün çalışma kendi lisansıyla (CREDITS.md)"
---

# Diagram Design (loader)

This skill is Cathryn Lavery's open-source `diagram-design` (MIT), pinned to a reviewed commit. Its full instructions, 54 type references, style guide, scripts and example assets are too large to bundle, so they are loaded from GitHub at the start of each use.

## Load the skill

1. Run in the workspace shell:
   ```
   D=/tmp/diagram-design
   [ -d "$D" ] || git clone -q https://github.com/cathrynlavery/diagram-design "$D"
   git -C "$D" checkout -q 8a6398c954b61fd98e0a7cfbd4f384ec10e1b7d6
   ```
2. Read `/tmp/diagram-design/skills/diagram-design/SKILL.md` in full and follow it as this skill's instructions.
3. Resolve every relative path it names (`references/...`, `scripts/...`, `assets/...`) against `/tmp/diagram-design/skills/diagram-design/`.
4. Use only that pinned commit. Do not pull newer versions unless the user asks.

If the clone fails (no network to GitHub), tell the user in one line and draw the diagram without the skill.

## Adjustments for this environment

- The upstream style-guide gate asks to customize colors and fonts. Changes to `style-guide.md` live only in the temporary clone, so they are lost between sessions. If the user gives a brand (colors, fonts, site URL), apply it for this run and remind them they can ask to remember it.
- Ignore upstream steps about filing GitHub issues or installing the skill elsewhere.
- Deliver the final diagram the normal way for this session (publish the HTML as an artifact, or send the file when the user asks for SVG/PNG).
- Reply to the user in Turkish.

---
Uyarlayan: Ömer Düğme · özgün kaynak ve lisansı için CREDITS.md
