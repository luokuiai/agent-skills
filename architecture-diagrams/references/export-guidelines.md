# Export and review

Keep the validated Archify candidate and HTML together. Treat any restyled document figure as a separate derivative. Preserve its editable source and check it independently after each change.

## Select the deliverable

- For interactive use, deliver the standalone HTML. Confirm that the primary question can be answered in the initial view.
- For a static document, use the format requested by the user or supported by the destination. Archify's SVG export requires Chrome or Chromium and a fresh output filename. Replace `<archify-dir>` with the installed skill directory.

  ```sh
  node "<archify-dir>/bin/export-svg.mjs" "<diagram.html>" "<figure.svg>" light
  ```

- For a raster image, use the viewer's PNG export or a browser rendering of the figure. For a high-resolution document image, start at twice the intended display width. Capture the figure bounds without viewer controls or empty viewport space.

## Check the destination

1. Open the export in a browser and in the intended document viewer. Check that fills, text, arrowheads, and legends survive. If cards become solid black or labels disappear, compare the same SVG in Chromium. Some converters fail to resolve CSS variables or embedded font styles. Use a browser-rendered PNG for incompatible destinations when the requested format permits it.
2. Check the rendered glyphs after fonts load. A font listed in a stylesheet can fall back to another font. Verify the title and body separately when typography matters. If exact typography exceeds the native renderer's options, preserve its output and apply the requested styling to a separate editable copy.
3. Inspect the result at the final column width. Trace the main path and an exception or alternate path where present. Check that critical details remain visible without hover, zoom, or an interactive panel. Ensure that labels, captions, and legends describe the same relationships.
4. For Markdown, embed the figure with a relative path and add a short conclusion. Check links from the document's directory, including any link to the interactive version. If the destination viewer is unavailable, describe which rendering was checked.
