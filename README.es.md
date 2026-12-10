# ColorFlow

<img src="image/android-chrome-192x192.png" alt="ColorFlow icon" width="96">

[English](README.md) · [Русский](README.ru.md) · [Español](README.es.md)

![JavaScript vanilla](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![Picker Canvas API](https://img.shields.io/badge/Picker-Canvas%20API-4472C4)
![Copy Clipboard API](https://img.shields.io/badge/Copy-Clipboard%20API-555555)
[![Check](https://github.com/d9911/ColorFlow/actions/workflows/check.yml/badge.svg)](https://github.com/d9911/ColorFlow/actions/workflows/check.yml)

Un conversor y explorador de colores en el navegador para HEX, RGB, HSL, CMYK, nombres de colores CSS y valores alfa.

**En línea:** [colorflow.d9911.org](https://colorflow.d9911.org/)

![Interfaz de ColorFlow](docs/screenshot.png)

## Funciones

- Convierte entre valores HEX, RGB, HSL y CMYK, incluido alfa en los formatos de entrada admitidos.
- Acepta nombres de colores CSS y ofrece una paleta Canvas y un control de alfa.
- Muestra los nombres de color exacto y más cercano, y copia los valores mostrados al portapapeles.
- Ofrece temas claro y oscuro y traducciones de interfaz en inglés, español y ruso.

## Ejecución local

Es un sitio estático. Desde la raíz del repositorio, sirve los archivos con cualquier servidor HTTP estático; por ejemplo:

```bash
python3 -m http.server 8000
```

Después abre [http://localhost:8000](http://localhost:8000).

## Estructura

```text
index.html       marcado de la aplicación
styles.css       estilos de la interfaz
script.js        lógica de conversión, paleta, portapapeles, tema e idioma
var.js           datos de nombres de colores
image/           iconos y manifiesto de aplicación web
```

## Tecnologías

HTML, CSS, JavaScript, Canvas API, Clipboard API y Web Storage API.

## Autor

Denis Gutsuliak ([d9911.org](https://d9911.org/)).

## Licencia

Lee los términos completos en [LICENSE](LICENSE).

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
