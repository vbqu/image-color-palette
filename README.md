# Image Color Palette · HueDocket

**Turn an image into ranked color swatches and reusable CSS or JSON tokens.**

[Download ZIP](https://github.com/vbqu/image-color-palette/archive/refs/heads/main.zip) · by [vbqu](https://github.com/vbqu) · [MIT](LICENSE)

![HueDocket with the built-in example](preview.png)

## Start here

Extract the entire ZIP and open **index.html** in a recent Chromium browser. Images are decoded locally. Inputs are limited to PNG, JPEG or WebP, 24 MB, 16 megapixels and 8192 pixels per side. The example is editable. Reset restores the demo and discards current edits.

Select a swatch for its hex code and approximate share of the sampled image.

The longest edge is sampled at up to 540 pixels. Pixels below 50% opacity are skipped. The tool groups RGB values into bins and ranks their average colors by frequency. Percentages use all included pixels, so a short list can total less than 100%. Save PNG exports the sampled source preview.

Use **Download** to save `palette.txt`. The example and your edits stay on your device.

## Optional Windows setup

Run **Install.cmd** after extracting. This copies the app into `%LOCALAPPDATA%\Programs\HueDocket` and adds **HueDocket.cmd** to the Start menu. Remove that folder and the launcher under `%APPDATA%\Microsoft\Windows\Start Menu\Programs` to uninstall. The installer has not been tested on Windows.

## Development

Edit **index.html** directly. No build step, network requests or accounts. Project code is [MIT](LICENSE).

Run the offline Chromium checks with Python 3.10+.

```sh
python -m pip install playwright pillow
python -m playwright install chromium
python test.py
```

Set `SCREENSHOT=1` to regenerate the README preview or `CHROMIUM` to select an installed executable.
