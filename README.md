# Lương Định Của – Nhà nông học vì dân, vì nước (web book)

- `site/` – the website. Static files, no build tools or dependencies; upload the folder as is.
- `text/book.txt` – the whole book as plain text; `text/pages/NNN.txt` – one file per PDF page.
- `tools/` – how the PDF became text and pictures.

View locally: `cd site && npx serve`, or any static server.

## Rebuild after correcting text
Corrections, contents, captions, tables and index terms live in `tools/content.py`. Then:

    cd tools && python3 build.py merged.json images.json ..

This rewrites `site/data`, `text/` and the version stamp in `site/sw.js`.

## From the PDF again (macOS)
1. Extract the page scans: `pdfimages -all book.pdf scans/p`
2. Read them with `vision_ocr.swift` (Apple Vision) and Tesseract (`vie`, best and fast models).
3. `merge.py <work_dir> merged.json` votes between the three readings word by word.
4. `images.py <scan_dir> ../site/img` crops and compresses the pictures (needs Pillow).
5. `build.py` as above. `fonts.sh` makes the small font files (needs fonttools, brotli).
