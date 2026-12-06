# Merge to PDF

[![PDFs made](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fabacus.jasoncameron.dev%2Fget%2Fkolosovtem%2Fpdf-merge&query=%24.value&label=PDFs%20made&color=e5402b&cacheSeconds=3600)](https://kolosovtem.github.io/pdf-merge/)

[Русский](README.md)

![Merge to PDF](docs/cover.png)

A free online tool: drop PDFs, photos, Word, Excel and text files, and get one tidy PDF. Everything is built right in your browser, nothing is uploaded.

**Open: [kolosovtem.github.io/pdf-merge](https://kolosovtem.github.io/pdf-merge/)** (switch to English with the EN button)

Ad: [Dobroe.agency](https://dobroe.agency)

## Privacy

- Your files never leave your device. The PDF is assembled in the browser on your computer or phone.
- No server, no database, no accounts. It is one `index.html` page plus libraries in `libs`.
- On kolosovtem.github.io the page sends a single anonymous "one more PDF made" ping for the counter above. No files, file names or personal data are sent.

## Formats

| Format | How it goes into the PDF |
|---|---|
| PDF | Pages are inserted as they are |
| JPG, PNG, WEBP, GIF, BMP, AVIF, HEIC | Centred on an A4 page or at their own size |
| Word (DOCX) | Text, headings, lists, tables and images |
| Excel (XLSX, XLS, ODS), CSV | A table per sheet |
| TXT, MD, JSON, code, RTF, HTML | Laid out on A4 pages |

Old DOC, PowerPoint and TIFF are not supported (browsers cannot open them). Save them as PDF or JPG first.

## How to use

1. Open [kolosovtem.github.io/pdf-merge](https://kolosovtem.github.io/pdf-merge/).
2. Drop files into the zone on the left or press "Choose from computer".
3. Reorder with the arrows or by dragging; remove with the cross.
4. Pick "Photos on A4" or "Original size".
5. Press "Make PDF", then "Download".

![The app](docs/screenshot.png)

![Result](docs/result.png)

## Host it on your own site

1. Code → Download ZIP.
2. Upload `index.html` and the `libs` folder over FTP, for example to `public_html/pdf/`.
3. Open `https://your-site/pdf/`. No PHP or database needed.

## Tested

- Chrome on desktop and at phone width (390 px).
- 10 test files of different formats merge into one PDF; unsupported formats get a clear message.
- Safari and Firefox not tested yet. Please report problems in [Issues](https://github.com/kolosovtem/pdf-merge/issues).

## Licenses

Page code: MIT, see [LICENSE](LICENSE). Libraries inside: [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT), [html2canvas](https://github.com/niklasvh/html2canvas) (MIT), [mammoth](https://github.com/mwilliamson/mammoth.js) (BSD-2), [SheetJS](https://github.com/SheetJS/sheetjs) (Apache 2.0), [heic2any](https://github.com/alexcorvi/heic2any) (MIT).

---

Say thanks: [t.me/dobroeagency](https://t.me/dobroeagency)

Made by [produmano.kg](https://produmano.kg)
