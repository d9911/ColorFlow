English | [Español](README.es.md) | [Русский](README.ru.md)

# ColorFlow

A browser colour converter and explorer for HEX, RGB, HSL, CMYK, CSS colour names, and alpha values.

## Web address

[color-flow.d9911.org](https://color-flow.d9911.org/)

## Features

- Converts between HEX, RGB, HSL, and CMYK values, including alpha in supported input formats.
- Accepts CSS colour names and offers a canvas palette plus an alpha slider.
- Shows the exact and closest colour names, and copies displayed values to the clipboard.
- Provides light and dark themes and English, Spanish, and Russian interface translations.

## Usage

1. Enter a colour value or choose one from the palette.
2. Adjust transparency if needed.
3. Copy a converted value or edit an output field and select **Update**.

## Run locally

This is a static site. From the repository root, serve the files with any static HTTP server, for example:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Structure

```text
index.html       application markup
styles.css       interface styles
script.js        conversion, palette, clipboard, theme, and language logic
var.js           colour-name data
image/           icons and web app manifest
```

## Technologies

HTML, CSS, JavaScript, Canvas API, Clipboard API, and Web Storage API.

## License

Distribution terms are provided in [LICENSE](LICENSE).

## Author

Denis Gutsuliak ([d9911.org](https://d9911.org/)).
