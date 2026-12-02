# Project Management & Delivery Specification

**Project Name:** Pixel Compression  
**Owner / Organization:** Pixelpanga Tech  
**Current Release:** v1.2 (Web Offline-First Edition)  
**Status:** In Production / Active Evolution

---

## 1. Project Vision & Objectives

Pixel Compression is engineered to solve a pervasive digital challenge: optimizing image payloads quickly, securely, and without compromising visual fidelity.

### Core Objectives
1. **Zero-Latency Ingestion:** Instantaneous drag-and-drop and clipboard paste without upload bottlenecks.
2. **Absolute Privacy:** 100% in-browser processing guaranteeing compliance with GDPR, HIPAA, and corporate data isolation rules.
3. **Frictionless UX:** Zero account registrations, zero payment walls, zero watermarks.
4. **Reliable Bulk Output:** Single-click zipped bundles for batch marketing and web development workflows.

---

## 2. Release Roadmap & Milestones

```mermaid
gantt
    title Pixel Compression Development Lifecycle
    dateFormat  YYYY-MM
    section Phase 1 (Web MVP)
    Core Engine & Canvas Pipeline    :done, 2026-08, 2026-09
    UI Overhaul & Animations        :done, 2026-09, 2026-10
    Brand Refresh & Dynamic Assets   :done, 2026-10, 2026-10
    section Phase 2 (Desktop Native)
    Tauri Framework Scaffolding     :active, 2026-11, 2026-12
    Native FS Batch Write Engine    : 2026-12, 2027-01
    Installer Build (.msi/.exe)     : 2027-01, 2027-02
    section Phase 3 (Advanced Media)
    Wasm AVIF & SVG Sanitization    : 2027-02, 2027-03
    Lossless PDF Vector Optimizer   : 2027-03, 2027-04
```

### Detailed Milestone Breakdown

| Milestone | Target | Focus Area | Status | Deliverables |
| :--- | :--- | :--- | :--- | :--- |
| **M1: Core Engine** | 2026-Q3 | Browser Processing | **Completed** | Canvas API, UPNG quantizer, JSZip bundling |
| **M2: UI & Polish** | 2026-Q4 | Design & Animation | **Completed** | Dark mode, micro-interactions, responsive grid, dynamic footer |
| **M3: Asset Consolidation** | 2026-Q4 | Resource Hygiene | **Completed** | Unified `assets/` structure, multi-format favicon |
| **M4: Pure Web Optimization** | 2026-Q4 | Lightweight Client Web | **Completed** | Clean zero-overhead static distribution, instant-load UI |
| **M5: Tauri Desktop (Phase 2)** | 2027-Q1 | Native App | **Planned** | Rust/Tauri desktop wrapper, zero-ZIP filesystem output |
| **M6: Wasm Codecs (Phase 3)** | 2027-Q2 | Advanced Formats | **Planned** | Native AVIF encoding, SVG optimization via SVGO WebAssembly |

---

## 3. Work Breakdown Structure (WBS)

### 1. Frontend & Presentation Layer
- `1.1` Design Token System (Light/Dark themes, CSS Custom Variables)
- `1.2` Responsive Layout Engine (Desktop 1fr:400px, Mobile Single-column)
- `1.3` Micro-Interactions (Floating banners, popIn items, trailing cursor)
- `1.4` Accessibility (Keyboard accessible triggers, ARIA states, semantic HTML)

### 2. Compression & Processing Engine
- `2.1` Input Ingestion (File selector, Dropzone, OS clipboard paste)
- `2.2` Binary Validator (Magic byte analysis for JPEG, PNG, WebP)
- `2.3` Decoding Engine (`createImageBitmap` with automatic EXIF orientation)
- `2.4` Resizing Math (Proportional aspect-ratio calculations)
- `2.5` Codec Encoders (WebP/JPEG Canvas blobs, UPNG color quantizer)
- `2.6` Concurrency Pool (3-worker promise executor)

### 3. State & Asset Management
- `3.1` Reactive State Array (`items` list with lifecycle tokens)
- `3.2` Memory Garbage Collection (`URL.revokeObjectURL`)
- `3.3` Resource Packaging (`assets/` directory structure, icon integration)
- `3.4` Batch Zip Bundler (`JSZip.js` memory store)

---

## 4. Quality Assurance & Testing Matrix

| Test Domain | Test Case | Target Metric | Verification Method |
| :--- | :--- | :--- | :--- |
| **Functional** | Drop invalid file (e.g. .exe / .pdf) | Displays "Invalid format." | Checked via Magic Byte sniffer |
| **Performance** | Batch 50x 5MB JPEG images | Zero browser crash; UI remains 60fps | Concurrency worker pool limits |
| **Memory** | Upload & delete 100 images sequentially | Zero memory leak | Verified object URL revocation |
| **Safety** | Upload > 100 Megapixel image | Clean abort with friendly notice | Safeguard at `bm.width * bm.height > 100e6` |
| **Cross-Platform** | Chrome, Edge, Safari, Firefox | 100% visual and functional parity | Verified across desktop browsers |
| **Offline-Mode** | Run with network disconnected | Full operational capability | All scripts bundled/cached; zero API calls |

---

## 5. Risk Assessment & Mitigation Strategies

| Risk Item | Likelihood | Impact | Mitigation Strategy |
| :--- | :---: | :---: | :--- |
| **Heavy Memory Consumption on Big Files** | Medium | High | Implemented hard 100MP ceiling and explicit buffer garbage collection via URL revocation. |
| **Third-Party CDN Downtime** | Low | Medium | Key libraries (`jszip`, `pako`, `upng`) are pinned to reliable cdnjs mirrors; future desktop release bundles them locally. |
| **Unsupported Image Formats (e.g. HEIC/TIFF)** | Medium | Low | Sniffer rejects unsupported formats upfront with clean UI toast alert; roadmap includes libheif wasm decoder. |
| **Stale Copyright Year on New Year** | Low | Low | Fully automated using client-side `new Date().getFullYear()` in footer. |
