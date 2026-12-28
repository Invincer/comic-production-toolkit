# AISys Comic Production Toolkit
A standalone, browser-based comic production utility by [AISys Studios](https://aisysstudios.com). No dependencies, uploads or paid APIs.

## Use
Open index.html in a modern browser. Add PNG/JPEG/WebP pages, reorder them, select dimensions, DPI and output format. Resize exports a ZIP; split cuts each source at its midpoint without resizing; merge uses the first two pages at the selected per-page dimensions. CBZ preserves original pixel dimensions but re-encodes images. PDF uses selected dimensions and DPI for physical page size and JPEG encoding. PNG and JPEG exports write actual density metadata. WebP density and EXIF-only source density are not supported. White background is used for transparent pixels. Quality applies to JPEG/WebP, not PNG. No CMYK, bleed or PDF/X certification. Large batches may exceed browser memory.

## Publish
Extract the ZIP, upload its contents to the root of Invincer/comic-production-toolkit, commit, then Settings > Pages > Deploy from a branch > main > /(root) > Save. Expected URL: https://invincer.github.io/comic-production-toolkit/.

## Verification
Test a single image, odd-width spread, two-page merge, queue reorder, PDF and CBZ exports. Verify exported PNG/JPEG density in an independent image editor. Check PDF physical dimensions and archive contents. Do not use for final print until independently verified.

Copyright Charles Phillips / AISys Studios. No license granted for redistribution or modification.
