# Validation

Checked on Windows on 2026-11-30 with Blender **5.2.0 LTS**, factory startup in background mode, and fontTools 4.69.1 loaded from an isolated workspace directory.

- Python source parses, add-on registration and unregistration succeed.
- Four glyphs (Latin A/B and Hebrew alef/bet) from an original geometric demo TrueType font import as editable Bézier curves.
- Modifying a Bézier point and its handles produces a changed exported A outline.
- The unedited B outline remains identical after export.
- Creating Hebrew anchors produces six anchor objects for the selected alef and bet.
- `docs/images/glyph-demo.png` was rendered in Blender from those actual imported/edited curve objects. Labels use Blender's built-in font. The geometric demo outlines were made for this check and do not use third-party font files.

This smoke check is not exhaustive testing of variable-font instancing, regenerated GPOS, installation through every Blender Preferences version, or complex production fonts. Blender 3.6 is the minimum declared in the supplied metadata, not a separately tested version.

The initial publication preserves supplied behavior and metadata, adding an SPDX GPL-3.0-or-later notice. The in-app dependency installer was not used during validation. No hard-coded credentials were detected in the supplied source.
