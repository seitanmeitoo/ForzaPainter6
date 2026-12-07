> [!WARNING]
> **This branch is frozen.** It keeps the original Python version of Forza Painter 6, and it is no longer maintained. A rewrite in Rust is in progress: see the [repository home page](https://github.com/seitanmeitoo/ForzaPainter6).

**🇬🇧 English** | [🇫🇷 Français](docs/fr/README.md)

# Forza Painter 6

[![License: MIT](https://img.shields.io/github/license/seitanmeitoo/ForzaPainter6)](LICENSE)

Tool that converts an image into geometric shapes (rectangles + rotated ellipses) and exports them as a JSON file for the **Forza Horizon 6** livery editor.

> This branch keeps the original Python implementation, in [legacy/](legacy/).

## Status

| Step | Status |
|---|---|
| Python generation + Tkinter GUI (step 1) | ✅ archived in [legacy/](legacy/) |

## Features

### Generation
- Loads any image (PNG / JPG / BMP)
- Automatic alpha channel detection. If the image is transparent, choose between:
  - **Keep transparency** (sticker mode): no shape placed on empty areas
  - **Replace with an opaque color** (color picker)
- **6 quality presets** adjustable via sliders; shape count capped at **3000** (FH6 limit)
- **6 shape types**: rectangles and rotated ellipses (native to FH6, lossless); circles, ellipses, rotated squares, triangles (converted/approximated on export)
- Background generation with live preview and progress

### Getting shapes into FH6
- **JSON export** compatible with FH6 / forza-painter

## Python version (legacy)

The old application (Tkinter GUI + Python generation engine, optional CuPy GPU acceleration) remains functional in [legacy/](legacy/):

```
pip install -r legacy/requirements.txt
python legacy/main.py
```

## Credits

See [NOTICES.md](NOTICES.md) for the full attribution chain.
