[English](README.md) | Español | [Русский](README.ru.md)

# ColorFlow

Un conversor y explorador de colores en el navegador para HEX, RGB, HSL, CMYK, nombres de colores CSS y valores alfa.

## Dirección web

[color-flow.d9911.org](https://color-flow.d9911.org/)

## Funciones

- Convierte entre valores HEX, RGB, HSL y CMYK, incluido alfa en los formatos de entrada admitidos.
- Acepta nombres de colores CSS y ofrece una paleta Canvas y un control de alfa.
- Muestra los nombres de color exacto y más cercano, y copia los valores mostrados al portapapeles.
- Ofrece temas claro y oscuro y traducciones de interfaz en inglés, español y ruso.

## Uso

1. Introduce un valor de color o elige uno de la paleta.
2. Ajusta la transparencia si es necesario.
3. Copia un valor convertido o edita un campo de salida y selecciona **Actualizar**.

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

## Licencia

Los términos de distribución se indican en [LICENSE](LICENSE).

## Autor

Denis Gutsuliak ([d9911.org](https://d9911.org/)).
