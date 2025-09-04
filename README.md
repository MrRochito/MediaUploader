# iOS Media App — Interview Prep (Senior iOS Engineer)

This repository documents a **practice project** I created to prepare for Senior iOS Engineer roles (inspired by the Zillow role requirements).  
The app simulates **real-world challenges with media ingestion, uploads, offline sync, and performance optimization**, built with Swift/SwiftUI.  
<img width="415" height="534" alt="Screenshot 2025-09-04 at 1 28 00 a m" src="https://github.com/user-attachments/assets/f3e9f6c3-f28e-46c6-9e99-e779027b1401" />
<img width="310" height="542" alt="Screenshot 2025-09-04 at 1 28 25 a m" src="https://github.com/user-attachments/assets/747afda6-8afb-4146-9019-41a6df969261" />
---

## 🎯 Objectives
- Practice **building robust, scalable, and affordable systems** in iOS.
- Apply **SwiftUI, async/await, SwiftData/Core Data, Obj-C interop**, and background tasks.
- Validate implementation with **acceptance criteria (ACs)** in *Given–When–Then* format.
- Add **test strategy** (unit, integration, UI, perf, accessibility) for each feature.
- Document design with **wireframes and flow diagrams**.

---

## 📌 Features (Tasks)

### 🗂 Uploads (Background Media Uploader)
- Background uploads with pause/resume/cancel.
- Progress, retries with backoff, and error banners.
- Resilient to background/kill and network loss.

### 🖼️ Gallery (Media Grid)
- Grid view for 1000+ images/videos.
- Caching, prefetching, smooth scrolling.
- Search and multi-selection with preview.

### 📝 Listing Details (Networking Layer)
- Async/await networking with retries.
- Skeleton loading, error retry, offline fallback.
- Optimistic favorite toggle.

### ⚙️ Obj-C Tools
- Small legacy utilities (sanitize filenames, strip EXIF).
- Swift wrapper with async API + error handling.

### 🚩 Feature Flags & Experimentation
- JSON-driven flags with control/variant preview.
- Event logging (shown/tapped).
- Kill switch support.

### 🔄 Offline-First Sync
- SwiftData-backed cache with optimistic updates.
- Offline create/edit, conflict resolution.
- Sync banners (Pending, Synced, Failed).

### 📊 System Design Demo (Upload Flow)
- Visualize end-to-end upload pipeline.
- KPI cards (success %, p95 upload time, battery).
- Controls for network loss, throttling, backgrounding.

---

## 📋 Documentation

- [Wireframes](docs/wireframes) — visual design of each task.  
- [Acceptance Criteria & Tests](docs/acceptance_criteria.md) — feature checklists in Given–When–Then format with test strategy.  

---

## 🔑 Skills Practiced
- **Swift / SwiftUI** (state management, performance tuning)  
- **Background tasks** (`URLSession`, `BGTaskScheduler`)  
- **Offline & caching** (SwiftData/Core Data, NSCache)  
- **API integration** (async/await, retries, error handling)  
- **Obj-C interop** (bridging, nullability)  
- **Feature flags** (safe rollouts, experimentation)  
- **System design & observability** (signposts, KPIs)  
- **Testing** (unit, UI, integration, perf, accessibility)  
- **Localization** (English/Spanish)  

---

## 🚀 Next Steps
- Implement core flows in SwiftUI (`src/`).
- Add unit/integration tests with XCTest.
- Use Instruments to profile and optimize.

---
