# Pixel Press Flow

1. **Input:** Drag-drop, file picker, paste, folder drop.
2. **Sniffing:** Check magic bytes (JPEG, PNG, WebP) → block invalid.
3. **Queue:** Load images.
4. **Process:**
   - EXIF auto-rotate via `createImageBitmap`.
   - Render to Canvas.
   - Compress:
     - PNG → `UPNG.encode` (lossy) or native blob (lossless) based on quality.
     - WebP / JPEG → `canvas.toBlob` exact user quality.
5. **Output:** Download single or ZIP all.
