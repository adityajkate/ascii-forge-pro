# ASCII Forge Pro

**ASCII Forge Pro** is a high-precision, fully client-side image-to-ASCII and Braille art generator. It runs entirely in the browser, requires no build step, no server, and no external API.

## Features

- **Three render modes**
  - **ASCII shading** â€” classic character-based tonal rendering.
  - **Braille** â€” high-resolution 2Ã—4 subpixel rendering using Unicode Braille characters.
  - **Edge / line art** â€” Sobel-based edge extraction for logos, sketches, and illustrations.
- **Advanced image pipeline**
  - Rec. 709 perceptual luminance conversion.
  - Robust auto-levels with percentile clipping.
  - CLAHE-inspired local contrast enhancement.
  - Bilateral edge-preserving denoising.
  - Gaussian unsharp masking with separate radius and amount controls.
  - Gamma, contrast, and brightness correction.
- **Professional dithering**
  - Direct mapping.
  - Serpentine Floydâ€“Steinberg error diffusion.
  - Atkinson dithering.
  - Sierra-3 dithering.
  - Bayer 8Ã—8 ordered dithering.
- **Flexible character ramps**
  - Ultra-detail 70-level ramp.
  - Fine 24-level ramp.
  - Classic 10-level ramp.
  - Block-character ramp.
  - Binary ramp.
  - Fully custom character ramp.
- **Color output**
  - Monochrome.
  - Source-color ASCII / Braille.
  - Terminal green.
  - Terminal amber.
- **Export**
  - Copy plain-text output.
  - Download `.txt`.
  - Download rendered `.png`.
- **Responsive, accessible interface**
  - Mobile-first responsive layout.
  - Keyboard shortcuts.
  - Live preview with debounce.
  - Drag-and-drop and clipboard paste.
  - Reduced-motion support.
  - Semantic controls and status announcements.

## Privacy

All image decoding, sampling, enhancement, dithering, and rendering happen locally in the browser.

- No image is uploaded.
- No account is required.
- No external API is called.
- No tracking or analytics are included.

## Getting started

1. Download `ascii-forge-pro.html`.
2. Open it in a modern browser such as Chrome, Edge, Firefox, or Safari.
3. Drop in an image, paste one with `Ctrl/âŒ˜ + V`, or use **Choose an image**.
4. Select a preset or adjust the pipeline manually.
5. Press **Generate**.
6. Copy the text, download it as `.txt`, or export a `.png`.

No installation, server, or internet connection is required after the file is opened.

## Render modes

### ASCII shading

ASCII shading maps each grid cell to one character based on its processed luminance. It is best for general photographs, portraits, landscapes, and stylized images.

### Braille

Braille mode divides every character cell into a 2 Ã— 4 dot matrix. Each dot is treated as an independent subpixel, allowing substantially more detail than ordinary ASCII.

For example, a 160-column ASCII output uses a 160 Ã— 80 character grid. Braille mode uses the same 160 Ã— 80 character grid, but represents a 320 Ã— 320 subpixel grid.

Use Braille mode for:

- Portraits.
- Detailed photographs.
- Fur, fabric, foliage, and textures.
- Gradients and subtle lighting.
- High-fidelity monochrome art.

### Edge / line art

Edge mode applies a Sobel gradient operator and maps edge strength to characters. It is useful for:

- Logos.
- Line drawings.
- Comics and illustrations.
- Architecture.
- Text-like images.
- High-contrast graphics.

## Processing pipeline

ASCII Forge Pro processes images in this order:

1. Decode the image with EXIF orientation awareness where supported.
2. Resize it to the target output grid using high-quality Canvas scaling.
3. Convert RGB values to perceptual luminance using Rec. 709 weights.
4. Apply optional auto-levels using a 0.2% percentile clip.
5. Apply optional CLAHE-style local contrast enhancement.
6. Apply optional bilateral denoising.
7. Apply Gaussian unsharp masking.
8. Apply gamma, contrast, and brightness adjustments.
9. Apply the selected dithering algorithm.
10. Map tones to ASCII characters, Braille dots, or edge output.

Heavy pixel processing runs in a Web Worker, keeping the user interface responsive.

## Controls

| Control | Purpose |
|---|---|
| **Preset** | Applies a curated set of pipeline settings. |
| **Render mode** | Chooses ASCII, Braille, or edge rendering. |
| **Width** | Sets the number of characters across the output. |
| **Cell ratio** | Corrects for the height-to-width ratio of monospace characters. |
| **Gamma** | Adjusts midtone response. |
| **Contrast** | Expands or compresses tonal separation. |
| **Brightness** | Lifts or darkens the overall image. |
| **Denoise** | Applies edge-preserving bilateral smoothing. |
| **Unsharp radius** | Controls the scale of detail enhancement. |
| **Unsharp amount** | Controls sharpening strength. |
| **Local contrast** | Applies CLAHE-style enhancement. |
| **Ramp** | Selects the character set used for shading. |
| **Dither** | Selects the tone-mapping strategy. |
| **Auto-levels** | Enables or disables histogram stretching. |
| **Polarity** | Optimizes output for dark or light backgrounds. |
| **Color** | Chooses monochrome, source color, green, or amber. |
| **Live preview** | Automatically regenerates output after changes. |

## Presets

| Preset | Best for | Typical settings |
|---|---|---|
| **Photo â€” balanced** | General photographs | Fine ramp, Floydâ€“Steinberg, moderate sharpening |
| **Portrait â€” smooth** | Faces and people | Lower sharpening, mild denoise, gentle contrast |
| **Logo â€” crisp** | Logos and graphics | Classic ramp, direct mapping, strong sharpening |
| **Dark photo** | Low-light images | Higher gamma, stronger CLAHE, brightness lift |
| **Text / line art** | Sketches, documents, diagrams | Edge mode, binary ramp, high contrast |
| **Braille â€” max detail** | High-detail photographs | Braille mode, Floydâ€“Steinberg, moderate sharpening |

## Recommended workflows

### Photographs

- Render mode: **ASCII shading** or **Braille**.
- Ramp: **Fine** or **Ultra**.
- Dither: **Floydâ€“Steinberg serpentine**.
- Width: **180â€“280**.
- Denoise: **0.15â€“0.35**.
- Unsharp amount: **0.3â€“0.6**.

### Portraits

- Render mode: **Braille** for maximum detail.
- Ramp: **Fine**.
- Gamma: **1.05â€“1.15**.
- Denoise: **0.25â€“0.45**.
- Unsharp amount: **0.2â€“0.4**.

### Logos

- Render mode: **ASCII shading** or **Edge / line art**.
- Ramp: **Classic** or **Blocks**.
- Dither: **Direct**.
- Contrast: **1.4â€“1.8**.
- Unsharp amount: **0.7â€“1.2**.

### Dark images

- Preset: **Dark photo**.
- Gamma: **1.25â€“1.5**.
- Local contrast: **0.4â€“0.7**.
- Brightness: **8â€“20**.

## Keyboard shortcuts

| Key | Action |
|---|---|
| `G` | Generate |
| `R` | Reset |
| `C` | Copy output |

Shortcuts are ignored while typing in text fields.

## Browser support

ASCII Forge Pro is designed for modern evergreen browsers.

- Chrome / Edge: fully supported.
- Firefox: fully supported.
- Safari: fully supported.
- Mobile browsers: supported, with a responsive layout.

Web Worker and Canvas APIs are required. `createImageBitmap` is used when available for improved EXIF orientation handling.

## Technical notes

- Luminance uses the Rec. 709 coefficients: `0.2126 R + 0.7152 G + 0.0722 B`.
- Auto-levels clips 0.2% of the histogram at both ends before stretching the remaining range.
- CLAHE uses 8 Ã— 8 tiles with contrast limiting and redistributes clipped histogram mass locally.
- Bilateral filtering preserves edges by weighting neighboring pixels by both spatial distance and luminance difference.
- Unsharp masking uses a separable Gaussian blur, which is more controlled than a simple box blur.
- Floydâ€“Steinberg dithering uses serpentine scanning to reduce directional artifacts.
- Braille output uses Unicode Braille patterns beginning at `U+2800`.
- PNG export measures the active monospace font to calculate character-cell dimensions.

## License

MIT License.

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files, to deal in the software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the software.

THE SOFTWARE IS PROVIDED â€œAS ISâ€, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
