# TASK

Create a HTML file that contain JS that generates an SVG file.

The form should take:

- File name: text, default `MelbPy Talk - FastAPI`
- Date: text in `dd/mm/yyyy` format
- Logo, one of:
  - Meet-up
  - Data & AI
  - Developers
  - Humanities
  - Ops & Cloud
  - Sci & Eng
  - Web
- Title: A textarea
- Body: A textarea

The SVG should immediately update when there is an edit.

The SVG output should look like mockup.svg, in this directory.

- The date is shown as e.g. `Thu 14 Jan`, with the year under `melbpy.org`.
- Title and body wrap to the mockup's text width; typed newlines are kept.
  The body follows the title, and long text may run off the bottom.
- An invalid or incomplete date leaves the date and year blank.

The date and title colour depends on the logo. Order the logo colours by hue into a
cycle (Meet-up, Data & AI, Developers, Humanities, Ops & Cloud, Sci & Eng, Web); each
logo uses a strong dark tone of the logo colour two places further round: its hue at
OKLCH lightness 0.357 with the most chroma sRGB allows.

It should use the melbourne-python-logo files from <https://github.com/MelbPy/melbpy-identity/tree/master/svg>

Lato (Regular and Heavy) is embedded in the SVG, so it renders without Lato installed.

Downloads:

- Download SVG
- Download PNG, 1800px wide

Both are named with a slug of the File name, e.g. `melbpy-talk-fastapi.svg`.

## Implementation

`index.html` is self-contained and works offline from `file://`. Don't edit it
directly: edit `template.html`, then run `python3 build.py`, which inlines:

- `assets/logos/*.svg`: the logos, with a white backing behind each badge label
- `assets/fonts/*.woff2`: Lato subset to Latin
- `assets/background.svg`: the triangle background taken from mockup.svg

`build.py` also computes each logo's date/title colour.
