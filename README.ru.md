# ColorFlow

<img src="image/android-chrome-192x192.png" alt="ColorFlow icon" width="96">

[English](README.md) · [Русский](README.ru.md) · [Español](README.es.md)

![JavaScript vanilla](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![Picker Canvas API](https://img.shields.io/badge/Picker-Canvas%20API-4472C4)
![Copy Clipboard API](https://img.shields.io/badge/Copy-Clipboard%20API-555555)
[![Check](https://github.com/d9911/ColorFlow/actions/workflows/check.yml/badge.svg)](https://github.com/d9911/ColorFlow/actions/workflows/check.yml)

Браузерный конвертер и инструмент для работы с цветами: HEX, RGB, HSL, CMYK, имена CSS-цветов и альфа-значения.

**Онлайн:** [colorflow.d9911.org](https://colorflow.d9911.org/)

![Интерфейс ColorFlow](docs/screenshot.png)

## Возможности

- Конвертирует значения HEX, RGB, HSL и CMYK, включая альфа-канал в поддерживаемых форматах ввода.
- Принимает имена CSS-цветов и содержит палитру Canvas и ползунок альфа-канала.
- Показывает точное и ближайшее название цвета и копирует отображаемые значения в буфер обмена.
- Поддерживает светлую и тёмную темы, а также английский, испанский и русский интерфейс.

## Локальный запуск

Это статический сайт. В корне репозитория запустите любой статический HTTP-сервер, например:

```bash
python3 -m http.server 8000
```

Затем откройте [http://localhost:8000](http://localhost:8000).

## Структура

```text
index.html       разметка приложения
styles.css       стили интерфейса
script.js        логика конвертации, палитры, буфера обмена, темы и языка
var.js           данные названий цветов
image/           иконки и манифест веб-приложения
```

## Технологии

HTML, CSS, JavaScript, Canvas API, Clipboard API и Web Storage API.

## Автор

Denis Gutsuliak ([d9911.org](https://d9911.org/)).

## Лицензия

Полные условия — в файле [LICENSE](LICENSE).

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
