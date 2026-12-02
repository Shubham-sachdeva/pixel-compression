# Technical Architecture Specification

**Project:** Pixel Compression (Pixelpanga Tech)  
**Platform:** Web / Client-Side Offline-First SPA  
**Target Environment:** Modern Web Browsers (Chrome, Firefox, Safari, Edge)

---

## 1. System Overview

Pixel Compression is a 100% client-side, browser-native image compression, conversion, and resizing platform. Unlike traditional image processing services that upload files to external servers or cloud buckets, all computation occurs directly inside the user's browser memory (V8/SpiderMonkey/JavaScriptCore) using Canvas APIs, TypedArrays, and WebAssembly-compatible algorithms.

### Core Architectural Principles
- **Zero-Server Footprint (Privacy First):** Images never leave the client's device. No telemetry, no backend dependencies, zero server data storage.
- **Concurrent Task Pooling:** Asynchronous queue with a 3-worker concurrency pool to prevent UI blocking while optimizing throughput.
- **Strict Binary Sniffing:** MIME validation through file magic bytes rather than trusting file extensions.
- **Memory Safety:** Proactive object URL lifecycle management (`URL.revokeObjectURL`) and explicit dimension limits (100 Megapixel ceiling) to prevent out-of-memory (OOM) browser tab crashes.

---

## 2. Architecture Diagram

```mermaid
graph TD
    subgraph Input Layer
        A1[Drag & Drop Zone] --> IN[Input Ingestion]
        A2[File Picker Input] --> IN
        A3[Clipboard Paste Event] --> IN
    end

    subgraph Validation & Queue
        IN --> SNIFF[Magic Byte Sniffer<br/>JPEG / PNG / WebP]
        SNIFF -->|Invalid Header| ERR[Error State: Invalid Format]
        SNIFF -->|Valid Header| DUP[Deduplication Check]
        DUP --> QUEUE[Processing Queue]
    end

    subgraph Concurrency Pool (Worker Threads)
        QUEUE --> POOL[Promise Worker Pool<br/>Max 3 Concurrent Tasks]
        POOL --> W1[Worker 1]
        POOL --> W2[Worker 2]
        POOL --> W3[Worker 3]
    end

    subgraph Transformation Pipeline
        W1 & W2 & W3 --> DEC[createImageBitmap<br/>EXIF Auto-Rotation]
        DEC --> RESIZE[Dynamic Aspect-Ratio Scaling]
        RESIZE --> DRAW[Canvas 2D Rendering<br/>High Smoothing Quality]
        DRAW --> COMP[Format-Specific Compression Engine]
    end

    subgraph Compression Engines
        COMP -->|WebP / JPEG| NATIVE[Canvas.toBlob Native Codec]
        COMP -->|Lossy PNG| UPNG[UPNG.js + Pako Quantizer]
        COMP -->|Lossless PNG| PBNATIVE[Canvas.toBlob PNG]
    end

    subgraph Output & Export
        NATIVE & UPNG & PBNATIVE --> OUT[Item Result Cache]
        OUT --> UI[Reactive UI Render]
        OUT --> DL_SINGLE[Single File Download]
        OUT --> DL_ZIP[JSZip Client-Side Multi-File Bundle]
    end
```

---

## 3. Processing Pipeline Deep Dive

### 3.1. Magic Byte Sniffing
Instead of trusting the `File.type` provided by the operating system or extension, the app inspects the initial 12 bytes of the raw `ArrayBuffer`:
- **JPEG:** `0xFF, 0xD8, 0xFF`
- **PNG:** `0x89, 0x50, 0x4E, 0x47`
- **WebP:** Bytes 0-3 `RIFF` (`0x52, 0x49, 0x46, 0x46`) and bytes 8-11 `WEBP` (`0x57, 0x45, 0x42, 0x50`)

### 3.2. Image Decoding & EXIF Normalization
Decoding is conducted using the native `createImageBitmap` API with `{ imageOrientation: 'from-image' }`. This ensures:
- EXIF orientation metadata is resolved prior to canvas rendering.
- Off-thread GPU-assisted bitmap decoding.
- Dimension limits: Bitmaps exceeding 100 Megapixels ($w \times h > 100 \times 10^6$) are halted immediately to avoid browser tab termination.

### 3.3. Aspect-Ratio Preserving Scaling
Canvas dimensions are recalculated based on user settings:
- **Both Width & Height Provided:** Scales proportionally via $r = \min(w_{target}/w_{src}, h_{target}/h_{src})$.
- **Width Only / Height Only:** Scales the opposing dimension proportionally.
- **Keep Original Size (`#nocmp`):** Bypasses dimension scaling entirely.

### 3.4. Compression Algorithms
| Target Format | Engine | Mechanism |
| :--- | :--- | :--- |
| **WebP** | Browser Native | `HTMLCanvasElement.toBlob(type, quality)` |
| **JPEG** | Browser Native | Fills `#ffffff` background (removes alpha) + native `toBlob(type, quality)` |
| **PNG (Lossy)** | `UPNG.js` + `pako.min.js` | Palette quantization into 2–256 colors (`UPNG.encode`) compressed via DEFLATE |
| **PNG (Lossless)** | Browser Native | Standard Deflate PNG export without color quantization |

### 3.5. Concurrent Worker Pool
Rather than processing all files in a single burst or running one by one, tasks are distributed into an asynchronous pool:
```javascript
async function pool(q) {
  const w = async () => {
    while (q.length) {
      const it = q.shift();
      if (items.includes(it)) await process(it);
      render();
    }
  };
  await Promise.all([w(), w(), w()]); // 3 concurrent workers
}
```
This ensures UI responsiveness (smooth animations, no lag) while saturating browser processing capacity.

---

## 4. State Management & Lifecycle

```
[User Drop/Paste]
      │
      ▼
┌──────────────┐
│  items: []   │ ◄─── Global reactive state array
└──────┬───────┘
       │
       ├─► Status: 'queued'
       ├─► Status: 'working'
       ├─► Status: 'done'   ───► Generates Blob & URL.createObjectURL
       └─► Status: 'failed' ───► Captures localized error string
```

### Memory Lifecycle & Cleanup
- Object URLs (`blob:...`) are cached in `it.url` (source preview) and `it.url2` (compressed preview).
- When an item is deleted or replaced, `URL.revokeObjectURL()` is immediately triggered.
- When generating downloads via temporary `<a>` anchors, URLs are revoked after a safe timeout (4,000ms).

---

## 5. Security & Isolation Model

- **No Remote Transmission:** All operations are client-local.
- **CSP Friendly:** Relies strictly on standard JS APIs and pinned CDN scripts (`JSZip`, `pako`, `UPNG.js`).
- **Sanitized Filenames:** Export filenames strip invalid filesystem characters (`/\:*?"<>|`) to prevent injection or invalid download naming.

---

## 6. Zero-Dependency Client-Side Architecture

Pixel Compression operates as a high-performance, purely client-side web application:
- **Zero Server Footprint:** Completely static HTML5/CSS3/Vanilla ES6 stack requiring no backend infrastructure.
- **Client-Side Processing:** All computations, downsampling, and compression operations run entirely within the user's browser memory via Canvas API, UPNG.js, and pako.
- **Clean Architecture:** Standard browser web architecture without service worker caching or manifest installation overhead, ensuring immediate updates and hassle-free deployment.


