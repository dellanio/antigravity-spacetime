# Contributing

Contributions to Antigravity Spacetime are welcome.

## Pull request workflow

1. Fork the repository and create a branch from `main`.
2. Make focused changes with clear commit messages.
3. Run the validation checks before opening a pull request.
4. Open a pull request against `main` describing what changed and why.

## Theme and asset guidelines

- Keep `themes/*.json` valid JSON and within the 64 KiB plugin theme limit.
- Keep SVG wallpapers well-formed UTF-8 XML within the 512 KiB limit, with no `<script>` or `<foreignObject>` elements and no external `href` subresources.
- Respect `@media (prefers-reduced-motion: reduce)` on all CSS animations.
- Maintain readable contrast between foreground text, accents, and dark backgrounds (WCAG AA: at least 4.5:1 for body text and primary controls, 3:1 for accents and comments).

## Running checks

Validate the theme manifest, palette schema, and SVG assets locally:

```sh
python -c "import json, pathlib, xml.etree.ElementTree as ET; m=json.loads(pathlib.Path('plugin.json').read_text()); t=json.loads(pathlib.Path('themes/antigravity-spacetime.json').read_text()); assert m['name']==t['id']; [ET.parse(w['src']) for w in t['wallpapers'].values()]; print('OK')"
```

If the Antigravity CLI is installed:

```sh
agy plugin validate . --strict
```
