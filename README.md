# Instant QR Generator

Create a QR code from a URL or plain text and export it as PNG or SVG. The generator runs in your browser and needs no account or backend. QR generation requires internet access to load `qr-code-styling` from `esm.sh`.

## Run it

Open [index.html](index.html) in a browser. If opening the file directly fails, serve the repository with `python3 -m http.server 8080` and visit `http://localhost:8080`. See the [run guide](HOW-TO-RUN.md) for other options.

## Customize a code

Enter a URL or text, choose a design preset, and adjust colors, gradients, corner shapes, and background transparency. You can add a label or upload a logo, choose an error correction level, and download the result. Scan the exported code before printing or sharing it, especially when using a logo or custom colors.

The browser remembers your theme and design settings in local storage when available. Choose **Reset design** to return to the default styling. Upload the logo again after reloading the page because the saved design excludes the logo file.

## License

[GNU General Public License v3.0](LICENSE.txt).
