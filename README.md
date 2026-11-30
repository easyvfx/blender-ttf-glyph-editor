# Blender TTF Glyph Editor

A free, open-source Blender add-on for importing TrueType glyphs as editable Bézier curves and saving edited outlines back to a `.ttf` font. Includes variable-font instancing and Hebrew mark anchors.

![Actual imported glyphs rendered in Blender](docs/images/glyph-demo.png)

## Install

1. Download `blender_ttf_glyph_editor.py` from this repository, or download and extract the repository ZIP.
2. In Blender, open **Edit → Preferences → Add-ons** and choose **Install from Disk…** (or **Install…** in older versions). Select the `.py` file and enable **TTF Glyph Editor**.
3. In the 3D Viewport, press **N** and open the **TTF Editor** tab.
4. If requested, click **Install fontTools**. This uses Blender's Python and pip and needs an internet connection.

The add-on declares Blender 3.6 as its minimum version. Installation menus vary by Blender version. There is no subscription or paid dependency.

## Workflow

1. Start in a clean scene and set **Font** to your source `.ttf`.
2. Choose typed text, all mapped characters, or all glyphs including unmapped alternates.
3. For a variable font, choose weight and other axis values; output will be a **static instance**, not an editable variable font.
4. Click **Import Glyphs**. Select curves, choose **Edit Selected Glyphs**, and move Bézier points/handles.
5. Optionally use **Create / Reset Anchors** for Hebrew marks and enable **Position points on save (GPOS)**.
6. Set **Output** to a new `.ttf` path and click **Save Edited Font**. With no output path, it writes an `_edited` copy beside the original.

Moving an object to organize the scene does not shift the exported glyph; object rotation and scale do affect its outline. Unchanged imported outlines are preserved. Keep only one edited copy of a glyph. Legacy glyph objects without an import baseline must be reimported.

## Limits

- Requires fontTools inside Blender's Python. The built-in installer writes to Blender's user script modules directory.
- Requires TrueType `glyf` outlines; CFF/OTF outlines are not supported.
- Only Bézier splines can be exported. Curve tolerance controls approximation back to TrueType quadratic curves.
- Fill preview uses Blender's fill rules and may look different for overlapping outlines. **Auto-fix contour direction** is off by default; use it deliberately when creating new contours.
- Hebrew GPOS/metrics regeneration is optional and can alter layout. Review the exported font in the application where it will be used.
- Supply a new output path to preserve existing files.

## Demonstration

The `docs/images` folder contains a demonstration generated from imported glyph curves using this add-on. See [VALIDATION.md](VALIDATION.md) for the tested Blender version and scope.

## License and attribution

The add-on is released under [GNU GPL version 3 or later](LICENSE). The original supplied `bl_info` author field (`Claude`) is retained; the project is published and maintained by [easyvfx](https://github.com/easyvfx).

fontTools is an external MIT-licensed dependency: https://github.com/fonttools/fonttools. Blender has its own license. Imported fonts and exported font data remain subject to their font licenses. This project does not include third-party font files or grant permission to redistribute fonts.

## Related tools

- [Nikud Transfer](https://github.com/easyvfx/nikud-transfer)
- [Hebrew Book Editor](https://github.com/easyvfx/hebrew-book-editor)

Issues and pull requests are welcome. Include Blender version, steps, and any error text. Share sample fonts only if their licenses allow it.

## עברית בקצרה

תוסף חינמי ובקוד פתוח לעריכת גליפים של גופני TrueType ב־Blender. התקינו את קובץ ה־Python כתוסף, פתחו את הלשונית **TTF Editor**, ייבאו גליפים, ערכו את עקומות ה־Bézier ושמרו גופן חדש. יש תמיכה בעוגני ניקוד וביצירת מופע סטטי מגופן משתנה. נדרש fontTools. רישיון התוסף אינו מחליף את רישיון הגופן.
