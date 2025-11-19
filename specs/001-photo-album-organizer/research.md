# Phase 0: Research & Technology Decisions

**Feature**: Photo Album Organizer  
**Date**: 2025-11-19  
**Purpose**: Resolve technical uncertainties and establish technology stack

## Research Tasks

### 1. SQLite Browser Integration

**Question**: How to integrate SQLite in a browser-based application?

**Decision**: Use **sql.js** (SQLite compiled to WebAssembly)

**Rationale**:
- SQLite officially compiled to WASM, actively maintained
- Runs entirely in browser with no server required
- ~800KB gzipped, acceptable for local-first app
- Synchronous API suitable for metadata operations
- Can persist to browser storage (IndexedDB) via VFS

**Alternatives Considered**:
- **IndexedDB directly**: Rejected - More complex API, lacks relational queries, no SQL convenience
- **LocalStorage**: Rejected - 5-10MB limit insufficient, no structured queries
- **SQLite over Origin Private File System**: Rejected - Limited browser support, more complex

**Implementation Notes**:
- Use sql.js with IndexedDB backend for persistence
- Initialize database on app load with schema migrations
- Wrap in DatabaseService for clean abstraction

### 2. File System Access API

**Question**: How to access user's local image files without uploading?

**Decision**: Use **File System Access API** with fallback to file input

**Rationale**:
- Native browser API for persistent file access with user permission
- Allows reading images directly from filesystem
- No file uploads or data transmission required
- Supported in Chrome 86+, Edge 86+ (primary target browsers)
- Can request directory handles for efficient album imports

**Alternatives Considered**:
- **File Input + Blob URLs**: Rejected - No persistent access, would need re-selection on reload
- **Electron wrapper**: Rejected - Violates lightweight constraint, adds complexity
- **FileReader API only**: Rejected - Can't maintain persistent file references

**Implementation Notes**:
- Store file handles in IndexedDB for persistence
- Provide fallback <input type="file"> for unsupported browsers
- Add feature detection and graceful degradation
- Request permissions on first use with clear explanation

**Browser Support Strategy**:
- Primary: Chrome/Edge with File System Access API
- Fallback: Firefox/Safari with file input (re-selection required)
- Display browser compatibility notice on unsupported browsers

### 3. JavaScript Testing Framework

**Question**: Best testing framework for Vite + vanilla JavaScript?

**Decision**: Use **Vitest** as primary test runner

**Rationale**:
- Native Vite integration, zero config needed
- Fast: uses Vite's transformation pipeline
- Jest-compatible API (describe, it, expect)
- Built-in coverage with c8
- Supports ESM out of the box
- Watch mode with HMR

**Alternatives Considered**:
- **Jest**: Rejected - Requires additional Vite plugin, slower, complex ESM setup
- **Mocha + Chai**: Rejected - More setup, no coverage built-in, older ecosystem
- **Web Test Runner**: Rejected - Optimized for web components, overkill for vanilla JS

**Testing Stack**:
- **Unit/Integration**: Vitest
- **E2E**: Playwright (cross-browser, modern, good Vite integration)
- **Coverage**: c8 (built into Vitest)
- **Mocking**: Vitest's built-in mock functions

**Implementation Notes**:
- Configure Vitest in vite.config.js
- Use happy-dom or jsdom for DOM testing
- Mock sql.js and File System Access API in tests

### 4. Image Thumbnail Generation

**Question**: How to generate performant thumbnails for tile view?

**Decision**: Use **Canvas API** for client-side thumbnail generation with caching

**Rationale**:
- Native browser API, no dependencies
- Can resize images efficiently
- Generate thumbnails at multiple sizes (150px, 300px for retina)
- Cache thumbnails in IndexedDB with Blob storage
- Offload to Web Worker for large batches

**Alternatives Considered**:
- **CSS object-fit**: Rejected - Still loads full images, bandwidth/memory waste
- **Server-side generation**: Rejected - No server in architecture
- **WebP conversion**: Rejected - Unnecessary complexity, thumbnails sufficient

**Implementation Strategy**:
- Generate thumbnails on first photo add
- Store thumbnails as Blobs in IndexedDB
- Lazy load with Intersection Observer
- Use Web Worker for batch processing to avoid blocking main thread

### 5. Drag and Drop Implementation

**Question**: Best approach for smooth drag-and-drop of albums?

**Decision**: Use **native HTML Drag and Drop API** with custom visual feedback

**Rationale**:
- Native browser support, accessibility built-in
- Keyboard navigation with space/enter
- Touch events can be added progressively
- Standard dragstart, dragover, drop events
- Can customize drag image and drop zones

**Alternatives Considered**:
- **Library (SortableJS, dnd-kit)**: Rejected - Minimize dependencies per requirement
- **Pointer Events API**: Rejected - More code to handle manually, no a11y by default
- **Touch-only gestures**: Rejected - Desktop users need mouse support

**Implementation Notes**:
- Use requestAnimationFrame for smooth visual updates
- Add CSS transforms for drag feedback (GPU-accelerated)
- Implement drop zones with visual indicators
- Persist order changes to SQLite immediately
- Add throttling to prevent excessive database writes

### 6. Virtual Scrolling for Photo Grids

**Question**: How to handle large photo albums (100+ photos) efficiently?

**Decision**: Implement **simple virtual scrolling** with Intersection Observer

**Rationale**:
- Intersection Observer API is native, performant
- Load/unload tiles based on visibility
- Simpler than full virtual scrolling libraries
- Adequate for 100-photo requirement (not thousands)
- Works with CSS Grid layout

**Alternatives Considered**:
- **Full virtual scrolling library**: Rejected - Overkill for 100 photos, adds dependency
- **Infinite scroll**: Rejected - Not appropriate for album browsing, user needs full view
- **Pagination**: Rejected - Breaks tile grid UX, adds navigation overhead

**Implementation Strategy**:
- Use CSS Grid for tile layout
- Lazy load images with Intersection Observer
- Unload off-screen images to free memory
- Maintain ~30-50 tiles in DOM at once
- Use placeholder images during loading

### 7. Date Grouping Strategy

**Question**: How to group albums by date on main page?

**Decision**: Group by **month and year** with visual separators

**Rationale**:
- Month granularity provides meaningful grouping without too many or too few groups
- Matches common photo organization patterns
- Easy to implement with JavaScript Date methods
- Visual separators (headers) make groups clear

**Alternatives Considered**:
- **Day granularity**: Rejected - Too many groups for typical use
- **Year only**: Rejected - Too coarse, hard to find specific albums
- **Smart grouping (events)**: Rejected - Too complex for MVP, no event detection

**Implementation Notes**:
- Parse album date to extract year-month
- Sort albums by date descending (newest first)
- Render month headers between groups
- Use CSS Grid for responsive group layout
- Store display order separately for drag-drop overrides

## Technology Stack Summary

| Category | Technology | Version | Rationale |
|----------|-----------|---------|-----------|
| Build Tool | Vite | 5.x | Fast, minimal config, native ESM |
| Language | JavaScript | ES2022+ | Per requirements, modern features |
| Database | sql.js | 1.10+ | SQLite in browser via WASM |
| Testing | Vitest | 1.x | Native Vite integration |
| E2E Testing | Playwright | 1.x | Cross-browser, modern |
| File Access | File System Access API | Native | Persistent local file access |
| Styling | CSS3 | Native | Custom properties, Grid, Flexbox |
| Linting | ESLint | 8.x | Standard JavaScript linting |
| Formatting | Prettier | 3.x | Consistent code style |

## Risk Assessment

### High Risk
- **Browser Compatibility**: File System Access API limited to Chrome/Edge
  - *Mitigation*: Feature detection + fallback to file input
  - *Impact*: Firefox/Safari users need to re-select photos on reload

### Medium Risk
- **Storage Limits**: IndexedDB quotas vary by browser (typically ~10-20% of disk)
  - *Mitigation*: Monitor usage, warn at 80%, respect 10GB limit
  - *Impact*: May need to prompt user to free space or reduce thumbnails

- **Performance**: 10GB of file references + thumbnails in IndexedDB
  - *Mitigation*: Virtual scrolling, lazy loading, thumbnail size optimization
  - *Impact*: Acceptable performance degradation with large collections

### Low Risk
- **SQL.js Bundle Size**: ~800KB gzipped
  - *Mitigation*: Load worker version, code splitting
  - *Impact*: Acceptable for local-first app

## Open Questions

None - all technical uncertainties resolved.

## Next Steps

Proceed to Phase 1: Design & Contracts
- Create data model documentation
- Define API contracts (internal service APIs)
- Generate quickstart guide
