# Pixel Compression Documentation Hub

Welcome to the comprehensive documentation suite for **Pixel Compression** (by **Pixelpanga Tech**). This repository contains technical specifications, architectural blueprints, design tokens, and project management artifacts.

---

## 📚 Documentation Index

| Document | Purpose & Scope |
| :--- | :--- |
| **[Architecture Specification](file:///c:/xampp/htdocs/Clude/docs/architecture.md)** | Deep dive into the client-side engine, binary sniffing, worker concurrency pool, memory safety, and codec pipelines. |
| **[Design System & UI/UX](file:///c:/xampp/htdocs/Clude/docs/design.md)** | Color tokens (Light/Dark themes), typography scales, animation physics, micro-interactions, and component library. |
| **[Project Management & Delivery](file:///c:/xampp/htdocs/Clude/docs/project-management.md)** | Product vision, release milestones, Work Breakdown Structure (WBS), QA testing matrix, and risk mitigations. |
| **[Execution Flow](file:///c:/xampp/htdocs/Clude/docs/flow.md)** | Concise step-by-step summary of the file ingestion and transformation pipeline. |
| **[Desktop Roadmap (Agent Plan)](file:///c:/xampp/htdocs/Clude/docs/agent.md)** | Outline for the upcoming Phase 2 Tauri-based native desktop application. |

---

## 🚀 Quick Architecture Summary

```
[Drop / Paste / Pick] 
       ▼
[Magic Byte Sniffer] ──► [3-Worker Concurrency Pool] ──► [Canvas / UPNG Codecs] 
                                                                 ▼
[Client-Side JSZip / Direct Download] ◄── [Reactive UI + Realtime Stats]
```

- **Zero Server Overhead:** 100% in-browser processing.
- **Privacy Guaranteed:** Files never leave the local environment.
- **High Concurrency:** 3-thread asynchronous queue prevents UI stutter.
- **Dynamic Assets:** Consolidated under the unified `assets/` directory.

---

*Maintained by Pixelpanga Tech.*
