# Собрать PDF

[![собрано PDF](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fabacus.jasoncameron.dev%2Fget%2Fkolosovtem%2Fpdf-merge&query=%24.value&label=%D1%81%D0%BE%D0%B1%D1%80%D0%B0%D0%BD%D0%BE%20PDF&color=e5402b&cacheSeconds=3600)](https://kolosovtem.github.io/pdf-merge/)

[English](README.en.md)

![Собрать PDF](docs/cover.png)

Бесплатная онлайн-программа: перетаскиваешь PDF, фото, Word, Excel и тексты, а получаешь один аккуратный PDF. Всё собирается прямо в браузере, файлы никуда не загружаются.

**Открыть: [kolosovtem.github.io/pdf-merge](https://kolosovtem.github.io/pdf-merge/)**

Реклама: [Агентство Добрых Дел](https://dobroe.agency)

## Зачем

Нужно отправить договор, скан паспорта, фото объекта и прайс одним файлом. Обычно это значит искать сайт-конвертер, загружать туда документы и ждать. Здесь проще: открыл страницу, бросил файлы, нажал «Собрать PDF». Без регистрации и без лимитов.

## Безопасность

- Файлы не уходят в интернет. PDF собирается на твоём компьютере или телефоне, в самом браузере.
- Нет сервера, базы данных и аккаунтов. Это одна страница `index.html` и библиотеки в папке `libs`.
- На kolosovtem.github.io страница отправляет только один анонимный сигнал «собран ещё один PDF» для счётчика выше. Ни файлы, ни их названия, ни данные о тебе не передаются.

## Что умеет

| Формат | Как попадает в PDF |
|---|---|
| PDF | Страницы вставляются как есть |
| JPG, PNG, WEBP, GIF, BMP, AVIF, HEIC | По центру листа A4 или в своём размере |
| Word (DOCX) | Текст, заголовки, списки, таблицы и картинки |
| Excel (XLSX, XLS, ODS), CSV | Таблица по листам |
| TXT, MD, JSON, код, RTF, HTML | Раскладывается по страницам A4 |

Не поддерживаются старые DOC, PowerPoint и TIFF (браузер их не открывает). Их лучше сначала сохранить в PDF или JPG.

## Как пользоваться

1. Открой [kolosovtem.github.io/pdf-merge](https://kolosovtem.github.io/pdf-merge/).
2. Перетащи файлы в зону слева или нажми «Выбрать на компьютере». Можно сразу много.
3. Поменяй порядок стрелками или перетаскиванием. Лишнее убирается крестиком.
4. Выбери, как ставить фото: «Фото на A4» или «Как есть».
5. Нажми «Собрать PDF», потом «Скачать».

![Окно программы](docs/screenshot.png)

Пример: договор, фото, коммерческое предложение, прайс и заметки превратились в один PDF на 6 страниц.

![Готовый PDF](docs/result.png)

На телефоне тоже работает:

<img src="docs/screenshot-phone.png" width="320" alt="На телефоне">

## Поставить на свой сайт

Нужен любой хостинг, PHP и база не нужны.

1. Скачай репозиторий: Code → Download ZIP.
2. Залей по FTP файл `index.html` и папку `libs` в нужную папку сайта, например `public_html/pdf/`.
3. Открой `https://твой-сайт/pdf/`.

Папку `docs` заливать не обязательно, там только картинки для этого описания и иконка вкладки.

## Проверено

- Chrome на компьютере и в ширине телефона (390 px).
- 10 тестовых файлов разных форматов собираются в один PDF, для неподдерживаемых форматов показывается понятное сообщение.
- Сборка работает без доступа к внешним сайтам: все библиотеки лежат рядом в `libs`.
- Safari и Firefox пока не проверялись. Если что-то не так, напишите в [Issues](https://github.com/kolosovtem/pdf-merge/issues).

## Лицензии

Код страницы: MIT, см. [LICENSE](LICENSE).

Внутри используются открытые библиотеки: [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT), [html2canvas](https://github.com/niklasvh/html2canvas) (MIT), [mammoth](https://github.com/mwilliamson/mammoth.js) (BSD-2), [SheetJS](https://github.com/SheetJS/sheetjs) (Apache 2.0), [heic2any](https://github.com/alexcorvi/heic2any) (MIT).

---

Сказать спасибо: [t.me/dobroeagency](https://t.me/dobroeagency)

Разработано [produmano.kg](https://produmano.kg)
