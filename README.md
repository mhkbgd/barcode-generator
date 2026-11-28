# QR Code Generator

A small Python tool that makes high-quality QR codes as PNG images. You can pick the colours,
put a logo in the middle, or add a short label, from the command line or from your own Python
code.

| Default | With a logo | With text |
| :---: | :---: | :---: |
| ![Purple QR code](docs/example-default.png) | ![Blue QR code with a logo](docs/example-logo.png) | ![QR code with the text SPI](docs/example-text.png) |

## Features

- Custom foreground and background colours
- High error correction (level H, about 30%), so the code still scans with a logo on top
- Optional logo in the centre (transparent PNGs work best)
- Optional text label in the centre or the top-left corner
- Large, sharp output (about 800 × 800 px)

## Tech stack

- Python 3.8+
- [qrcode](https://pypi.org/project/qrcode/) to build the QR code
- [Pillow](https://pypi.org/project/pillow/) to draw the logo and text and save the PNG

## Installation

```bash
git clone https://github.com/mhkbgd/barcode-generator.git
cd barcode-generator
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

### From the command line

```bash
# Basic QR code, saved as qr_code.png
python qr_code_generator.py "https://example.com"

# Your own colours and file name
python qr_code_generator.py "https://example.com" -o my_qr.png --color "#1f6feb" --background white

# With a logo in the centre
python qr_code_generator.py "https://example.com" --logo logo.png

# With a short label
python qr_code_generator.py "https://example.com" --text SPI --position center
```

| Option | Default | Description |
| --- | --- | --- |
| `data` | *(required)* | The URL or text to encode |
| `-o`, `--output` | `qr_code.png` | Output file |
| `--color` | `#8b43c9` | QR code colour (name or hex) |
| `--background` | `white` | Background colour |
| `--logo` | none | Image to put in the centre |
| `--text` | none | Short text to draw on the code |
| `--position` | `center` | Where the text goes: `center` or `corner` |

Run `python qr_code_generator.py --help` to see them all.

### From Python

```python
from qr_code_generator import generate_qr_code

generate_qr_code(
    data="https://example.com",
    filename="my_qr.png",
    fill_color="#8b43c9",   # QR code colour
    back_color="white",     # background colour
    logo_path=None,         # e.g. "logo.png"
    text="SPI",             # optional label, or None
    position="center",      # "center" or "corner"
)
```

## Functions

### `generate_qr_code(data, filename, fill_color, back_color, logo_path, text, position)`

Builds the QR code, adds the logo and text if given, and saves it as a PNG.

### `add_logo_to_qr(qr_image, logo_path)`

Resizes the logo to one fifth of the QR code's width and pastes it in the centre, keeping
transparency.

### `add_text_to_qr(qr_image, text, position)`

Draws the text on a white box in the centre or the top-left corner. It uses Arial if it's
installed and Pillow's built-in font otherwise.

## Tips

- Keep logos and text small. Error correction can make up for about 30% of the code being
  covered, but not more.
- Dark codes on a light background scan best. Test the result with your phone before printing.

## License

This project is licensed under the [MIT License](LICENSE).
