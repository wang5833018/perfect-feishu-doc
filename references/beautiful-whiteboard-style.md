# Beautiful Whiteboard Style

Use this reference to make Feishu/Lark editable whiteboards look polished while staying import-safe. It is adapted from `zarazhangrui/beautiful-feishu-whiteboard`.

## When To Read

Read this when the user asks for a beautiful, polished, branded, poster-like, infographic, playful, editorial, or style-specific Feishu whiteboard. If the user only wants a quick utilitarian diagram, the main `SKILL.md` rules are enough.

## Style Selection

Pick one style from this table before drawing. If the user names a mood, match it. If unsure, choose a balanced professional style such as `coral`, `raw-grid`, `riptide-cobalt`, or `soft-editorial`. Do not open or compare many style templates during normal work.

Restrained:

- `avocado-press`: clean duotone, white with blue and lime; modern and airy.
- `grove`: editorial parchment and forest green; serious and grounded.
- `jade-lens`: calm minimal green; refined.
- `long-table`: warm rustic rust ink; menu-like.
- `macchiato`: warm almond and espresso; quiet.
- `monochrome`: minimal text-first cream and ink.
- `papier-bleu`: airy cream, aqua, navy; artful.
- `reading-room`: quiet institutional cream, clay, lilac.
- `salmon-stamp`: clean white, salmon, green; light poster feel.

Balanced:

- `apricot-arc`: warm retro geometric.
- `berry-pop`: white, raspberry, periwinkle; fresh.
- `bold-poster`: loud type with red accent.
- `checker-bloom`: playful mint, cobalt, green.
- `cobalt-bloom`: blush canvas, cobalt shapes, oversized type.
- `coral`: warm friendly cream, coral, ink.
- `cut-bloom`: calm warm color blocks.
- `editorial-forest`: bookish forest green and rose.
- `lime-slab`: electric modern SaaS.
- `linen-cut`: tasteful mid-century blue and green.
- `pin-and-paper`: clean white with cobalt and yellow.
- `raw-grid`: sharp digital brutalism; white, black, blush.
- `riptide-cobalt`: bold low-density cobalt poster.
- `soft-editorial`: warm magazine pastel feel.
- `violet-marker`: modern white with violet and lime.

Bold:

- `block-frame`: maximal candy sticker-book.
- `burst-panel`: energetic dashboard with marigold and lavender.
- `confetti-wedge`: celebratory pastel.
- `court-press`: sporty energetic green and pink.
- `crayon-stack`: primary bright, loud, fun.
- `grove-block`: confident green brand-forward blocks.
- `mint-brut`: friendly app-like candy.
- `neo-grid-bold`: structured editorial grid with lemon accent.
- `riso-brut`: neo-brutalist explanatory diagrams; cream, green, pink, orange, heavy ink.
- `specimen-bold`: loud type specimen, paper, ink, green, yellow.
- `stencil-tablet`: retro print blocks, orange, magenta, teal.

## Palette Defaults

Use these compact defaults if the exact template is not locally available:

- Professional architecture: canvas `#FFFFFF`, ink `#111827`, blue `#2563EB`, green `#16A34A`, orange `#F97316`, muted fill `#F3F4F6`.
- Warm editorial: canvas `#F5F0E8`, ink `#1A1A1A`, coral `#E85D5D`, teal `#2D7E73`, cream panel `#FFF8EE`.
- Riso/brutalist: canvas `#EFE9D9`, ink `#0F0F0F`, green `#1F8A4C`, pink `#F06CA8`, orange `#E85A1F`, yellow `#F5C518`.
- Cobalt poster: canvas `#FDF0E0`, ink `#1A2240`, cobalt `#375DFE`, paper `#F4EFE9`.

Use two or three accent colors per board, not every color in the palette.

## Medium Rules From Beautiful Feishu Whiteboard

- Feishu uses one board font; do not set `font-family`.
- Keep text as `<text>`/`<tspan>`, never glyph paths.
- Prefer native shapes: rect, rounded rect, circle, ellipse, straight line, right-angled polyline, text.
- Treat polygon and freeform path as risky; avoid them for structure.
- Use `marker-end`/`marker-start` for arrows; never draw a separate triangle or chevron arrowhead.
- Avoid gradients, filters, patterns, masks, clip paths, blur, and opacity.
- Hard offset shadows are allowed only as duplicate solid shapes behind the main shape.
- Use solid lighter colors instead of alpha.
- Text color can be correct on the live board but unreliable in exported PNG; verify layout via PNG and color via live board/raw output when needed.
- Do not place meta text on the board: no prompt restatement, source notes, style labels, file paths, or tool names.
- Work in a logical coordinate space around 1600 to 1700 pixels wide for complex boards, or smaller if the content is simple.
- Render, inspect, and fix locally before publishing; then inspect the live Feishu preview.

## Style Application

Use the style to constrain color, stroke, corner radius, density, and mood. Do not copy decorative organic forms. If a style image implies flowers, waves, stickers, or cut-paper shapes, translate the mood into rectangles, circles, rules, and spacing.

For technical diagrams, favor readability over ornament:

- Group related nodes with bands or containers.
- Keep connector directions consistent.
- Reserve saturated colors for role or state, not random decoration.
- Use large section titles and short labels.
- Wrap CJK labels generously.
