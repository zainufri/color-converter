# Color Converter

A single-file color converter for designers and developers. Type a HEX code or pick a color and get everything you need in one page.

Made by **Zainufri**.

## Features

- Convert HEX to RGB, CMYK, HSL, and HSV, with one-click copy
- Nearest color name from a list of 60,000 names
- Tint and shade scale (50 to 950) with a "Copy as CSS" button for custom properties
- CMYK ink amounts
- Color harmonies: complementary, analogous, triadic, split complementary, tetradic, monochromatic
- WCAG contrast checker (AA and AAA for normal text, large text, and UI components)
- Light and dark theme that follows the system setting
- No build step, no dependencies, works offline (except the web font)

## Usage

Open `index.html` in a browser, or host it with GitHub Pages:

1. Go to **Settings → Pages**.
2. Choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Save. The site appears at `https://<username>.github.io/<repo>/`.

## About the color names

The list has 60,000 entries:

- About 32,000 are real names merged from the sources in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
- About 27,500 are generated variants of real names (for example "Dusty" or "Midnight" plus an existing name), with the color shifted to match. They are not official or standardized names.
- Names are not Pantone names. If a color has no exact match, the app shows the nearest name plus a short code.

## License

The code is released under the [MIT License](LICENSE). The color name data keeps the licenses of its sources, listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
