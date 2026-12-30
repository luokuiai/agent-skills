# Visual style for document figures

Follow the target document or an approved reference first. For native Archify output, use supported layout, semantic roles, and legend settings. Let the renderer own geometry and theme defaults. For editable figures and controlled exports, use the light document style below as a starting point. Keep these reference measurements separate from the Archify JSON schema.

## Type and spacing

Use a single figure title. Pair a concise name with a second line describing the action, outcome, or constraint. For Chinese, prefer `Source Han Serif SC` or `Noto Serif CJK SC` for titles and `Source Han Sans SC` or `Noto Sans CJK SC` for labels and body text. Use a font with matching glyph coverage for other languages. Check mixed scripts, punctuation, and identifiers in the rendered export.

| Element | Starting size at 1680 px width | Treatment |
| --- | --- | --- |
| Figure title | 42–46 px | Left aligned, medium weight, dark ink |
| Group heading | 26–32 px | Medium weight, group accent |
| Node or card name | 22–26 px | Medium weight, dark ink |
| Explanation | 18–20 px | Regular weight, muted ink |
| Connector label | 17–18 px | Short verb phrase along a clear segment |

Start with a 56 px outer margin, 24–32 px card padding, and 24–40 px between groups. Use 12–16 px corner radii for groups and smaller radii for nested nodes. Allow a clear gap between an icon and its label. Keep icons consistent in stroke, size, and alignment.

Estimate the displayed type size as `source size × displayed width / source width`. A 20 px label on a 1680 px canvas becomes 10 px in an 840 px column. If the text is hard to read, shorten labels, reduce columns, or split the figure. Increasing raster resolution alone preserves that displayed size.

## Light palette

Use whitespace, alignment, and type weight to establish hierarchy. Keep most surfaces white. Give blue one consistent purpose across the series, such as identifying the main path. Add teal only when a second relationship or outcome needs emphasis.

| Role | Color | Application |
| --- | --- | --- |
| Canvas and cards | `#FFFFFF` | Flat surfaces with generous whitespace |
| Group background | `#F5F8FB` | Shared bands or column headers |
| Divider | `#D6E0EA` | Subtle separators between aligned groups |
| Primary ink | `#1E3046` | Figure titles, group names, and feature names |
| Secondary ink | `#465C74` | Explanations, captions, and connector labels |
| Slate | `#64788D` | Secondary paths and meaningful boundaries |
| Blue | `#285D99` on `#EDF4FC` | Primary path, selected group, or header icons |
| Teal | `#176D67` on `#EFF8F6` | Optional secondary emphasis |

For a feature grid, use the same pale header treatment across peer columns. Keep the cards white and align their text. A small blue icon beside each heading ties the columns together. For a comparison, tint a single option only when the evidence supports highlighting it. Label planned and optional items in words.

Use flat fills and fine rules. Leave decorative gradients, shadows, and background grids out of document figures. When a boundary carries meaning, use a slate outline and a label. Keep Archify component types faithful to their roles, even when the native theme assigns additional colors.

## Connections

Reserve channels between groups. Prefer short orthogonal routes with arrowheads ending at the target boundary. Put labels on long clear segments, away from elbows and junctions. Use fine borders around 1–1.5 px and slightly heavier routes around 1.8–2 px at the reference width.

For a runtime figure, use solid blue for direct calls, dashed teal for asynchronous work, and dotted slate for shared dependencies. Give each line style one meaning within a figure. Check that the labels and patterns still communicate the distinction in grayscale. Where Archify supplies a legend, verify that it matches the actual domain and visible relationships.
