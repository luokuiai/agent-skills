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

## Overview palette

Use white `#FFFFFF` for the canvas and gutters. Keep the figure title and feature names in dark ink `#1C2A3B` and supporting text in blue-gray `#45566D`. Let large, low-saturation backgrounds separate groups. Use a darker shade of each hue for the section heading and line icons.

| Family and suggested role | Section fill | Heading and icon | Icon disc |
| --- | --- | --- | --- |
| Blue · primary surface | `#F1F6FD` to `#E6EFFB` | `#345C92` | `#DFEAF9` |
| Sand · access | `#F9F5EF` | `#80603D` | `#F0E3D2` |
| Lilac · external connections | `#F6F2FA` | `#624D83` | `#E8DEF3` |
| Mint · shared resources | `#F0F7F6` | `#326562` | `#DBEDE9` |
| Apricot · supporting process | `#FAF4EC` | `#80551E` | `#F6EACF` |
| Blue-gray · common controls | `#F3F5F8` | `#495C77` | `#DCE8F8` |
| Lavender · secondary functions | `#F8F4FB` | `#624D83` | `#EAE3F3` |

Select the families that fit the content. For a single focal panel, use the blue gradient from top left to bottom right. Use solid fills elsewhere. Give peer groups equal visual weight and keep their headings aligned. Reserve white inset cards for distinct actions, examples, or detailed paths.

Place a fine rule below each section heading using the heading color at about 20% opacity. Separate neighboring groups with white space. For meaningful boundaries, add a visible outline and a label. Mark planned items with a dashed outline and a short status label.

Center a line icon on a pale circular disc for each item in a shared band. When items refer to groups elsewhere, repeat those groups' icon and disc colors. Keep labels in the common text colors. Use smaller discs in compact rows and omit the disc where the icon already sits inside a tinted card.

For native Archify output, preserve component types and legend meanings. When the theme cannot express the requested palette, follow the [export guide](export-guidelines.md) to style a separate editable document copy and inspect its rendered colors.

## Connections

Reserve channels between groups. Prefer short orthogonal routes with arrowheads ending at the target boundary. Put labels on long clear segments, away from elbows and junctions. Use fine borders around 1–1.5 px and slightly heavier routes around 1.8–2 px at the reference width.

For a runtime figure, use solid blue `#345C92` for direct calls, dashed teal `#326562` for asynchronous work, and dotted slate `#495C77` for shared dependencies. Give each line style one meaning within a figure. Check that the labels and patterns still communicate the distinction in grayscale. Where Archify supplies a legend, verify that it matches the actual domain and visible relationships.
