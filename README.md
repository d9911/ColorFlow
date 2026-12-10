# ColorFlow

<img src="image/android-chrome-192x192.png" alt="ColorFlow icon" width="96">

[English](README.md) · [Русский](README.ru.md) · [Español](README.es.md)

![JavaScript vanilla](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![Picker Canvas API](https://img.shields.io/badge/Picker-Canvas%20API-4472C4)
![Copy Clipboard API](https://img.shields.io/badge/Copy-Clipboard%20API-555555)
[![Check](https://github.com/d9911/ColorFlow/actions/workflows/check.yml/badge.svg)](https://github.com/d9911/ColorFlow/actions/workflows/check.yml)

A browser colour converter and explorer for HEX, RGB, HSL, CMYK, CSS colour names, and alpha values.

**Live:** [colorflow.d9911.org](https://colorflow.d9911.org/)

![ColorFlow interface](docs/screenshot.png)

## Features

- Converts between HEX, RGB, HSL, and CMYK values, including alpha in supported input formats.
- Accepts CSS colour names and offers a canvas palette plus an alpha slider.
- Shows the exact and closest colour names, and copies displayed values to the clipboard.
- Provides light and dark themes and English, Spanish, and Russian interface translations.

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

## Author

Denis Gutsuliak ([d9911.org](https://d9911.org/)).

## License

Read the complete terms in [LICENSE](LICENSE).

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
