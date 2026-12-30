# html

Install the [format service](https://github.com/hilen/formats) before using this package.

The HTML renderer uses headless
Chromium with page scripts disabled. Use `html.render_pdf_with` and
`PdfOptions` to select screen styles or supply resources by URL. The renderer
blocks requests for resources that the caller did not supply. `HILEN_CHROMIUM`
selects a browser executable.

Use `html.escape_text` before inserting plain text into markup.
