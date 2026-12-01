# EzOrder Maker

Make order sheets for kids' clothing export orders: styles, colours or prints, sizes and quantities.
It gives you a printable **PDF** and an editable **Excel** file.

**Live app:** https://bhuvenkhatri.github.io/order/

It is a single web page (`index.html`). There is no server and no login. Everything runs in your browser,
and your sheet is saved on your device automatically.

## Two kinds of sheet

| Sheet type | Use it when | Layout |
|---|---|---|
| **Style-wise** | One quantity row per style | Style picture, colour collage, sizes across |
| **Print-wise** | Quantities for each print | Print photos across, sizes down, totals per print and per size |

Pick the type at the top. Each style also has a small **Print** switch, so one style can use the other
layout. A sheet can mix both kinds.

## How to use

1. Enter the customer name, country and date.
2. Add styles. Give each one a name, sizes and quantities, a style picture and colour or print photos.
   - Drag and drop or paste pictures.
   - Use **✂ Zoom / crop** on the style picture to cut it to a shape (Original, Square, 3:4, Tall).
3. Click **👁 Preview pages** to see the pages before you make the files.
4. Click **Create Excel + PDF**, then save or share the files.

You can also **Import Excel**: open an Excel file made by this app to keep working on it.
Pictures come back one by one, not as a collage.

## Preview and page fit

| Control | What it does |
|---|---|
| **Pages − / +** | Make the sheet fit fewer or more pages. With **+** the rows get taller and the pictures bigger, so each page is filled. |
| **Height slider** (30%–300%) | Changes the row height for the whole sheet. Only the height changes; the width always stays full. |
| **Slider on each style** (50%–250%) | Makes just that style taller or shorter. Move it and let go. |
| **Reset** | Sets the row height back to 100%. |

The PDF and the Excel use the same page plan, so they break pages in the same places as the preview.

## Good to know

- **Sizes:** missing smaller sizes are added with 0, from S up to the largest size you entered.
  Example: M and XL entered → S, L are added with 0.
- **Margins:** 5 mm on all four sides (PDF and Excel print setup).
- **PDF size:** pictures are put in the PDF at print size (220 dpi), so the PDF stays small.
  The Excel keeps bigger pictures for editing, so it is larger.
- **One sheet at a time:** starting a new sheet or importing replaces the current one.
  Make the Excel first if you want to keep it.
- **Print:** 🖨 Print sends the PDF to the Print Station on your Wi-Fi.

## Built with

- [ExcelJS](https://github.com/exceljs/exceljs) 4.4.0 — Excel files
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 — PDF files
- [PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174 — page preview

All of these load from a CDN, so the app needs internet the first time it opens.

## Update the live app

Upload the new `index.html` to this repository (the `order` repo).
GitHub Pages updates the live app in 1–2 minutes.
