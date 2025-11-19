# Tasks: Photo Album Organizer

**Input**: Design documents from `/specs/001-photo-album-organizer/`
**Prerequisites**: plan.md, spec.md, data-model.md, contracts/, research.md, quickstart.md

**Tests**: Tests are NOT included per specification (no TDD requirement in spec.md)

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- Single project structure: `src/`, `tests/` at repository root
- Paths based on plan.md project structure

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create project directory structure (src/models/, src/services/, src/components/, src/utils/, src/styles/, tests/unit/, tests/integration/, tests/e2e/)
- [ ] T002 Initialize Node.js project with package.json and install Vite 5.x as build tool
- [ ] T003 [P] Install core dependencies: sql.js 1.10+, Vitest 1.x, Playwright 1.x
- [ ] T004 [P] Configure ESLint 8.x and Prettier 3.x with config files
- [ ] T005 [P] Setup Vite configuration in vite.config.js with Vitest integration
- [ ] T006 [P] Create HTML entry point at src/index.html with basic structure
- [ ] T007 [P] Create main entry point at src/main.js for app initialization
- [ ] T008 [P] Setup CSS structure with src/styles/main.css and src/styles/variables.css
- [ ] T009 [P] Configure Playwright for E2E testing in playwright.config.js

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T010 Create database schema migration at src/migrations/001_initial_schema.sql with albums, photos, and storage_quota tables
- [ ] T011 Implement DatabaseService wrapper in src/services/DatabaseService.js for sql.js operations with IndexedDB persistence
- [ ] T012 Implement FileService wrapper in src/services/FileService.js for File System Access API with feature detection and fallback
- [ ] T013 [P] Create validation utilities in src/utils/validation.js for file type and size validation
- [ ] T014 [P] Create date utilities in src/utils/dateUtils.js for album grouping by year-month
- [ ] T015 [P] Create image utilities in src/utils/imageUtils.js for thumbnail generation with Canvas API
- [ ] T016 Implement Album model in src/models/Album.js with validation rules
- [ ] T017 Implement Photo model in src/models/Photo.js with validation rules
- [ ] T018 Setup error classes (ValidationError, NotFoundError, StorageQuotaError, PermissionError) in src/utils/errors.js
- [ ] T019 Initialize IndexedDB object stores (fileHandles, thumbnails, sqliteDB) in DatabaseService
- [ ] T020 Test DatabaseService initialization and schema creation with unit tests in tests/unit/services/DatabaseService.test.js
- [ ] T021 Test FileService with feature detection and file selection mocking in tests/unit/services/FileService.test.js

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - View Photos in Albums (Priority: P1) 🎯 MVP

**Goal**: Enable users to view their photo collection organized into albums with tile-based photo viewing

**Independent Test**: Create sample albums with photos via direct service calls, verify clicking album displays photos in tile grid, verify navigation back to main page works

### Implementation for User Story 1

- [ ] T022 [P] [US1] Implement AlbumService.getAlbums() method in src/services/AlbumService.js for retrieving all albums
- [ ] T023 [P] [US1] Implement AlbumService.getAlbum() method in src/services/AlbumService.js for retrieving single album by ID
- [ ] T024 [P] [US1] Implement PhotoService.getPhotosInAlbum() method in src/services/PhotoService.js for retrieving photos by album
- [ ] T025 [P] [US1] Implement PhotoService.getPhotoThumbnail() method in src/services/PhotoService.js for thumbnail retrieval
- [ ] T026 [US1] Create AlbumCard component in src/components/AlbumCard.js to display individual album with cover photo
- [ ] T027 [US1] Create AlbumList component in src/components/AlbumList.js to display grid of albums on main page
- [ ] T028 [US1] Create PhotoTile component in src/components/PhotoTile.js for individual photo display with lazy loading
- [ ] T029 [US1] Create PhotoGrid component in src/components/PhotoGrid.js for tile-based photo viewer with virtual scrolling
- [ ] T030 [US1] Implement Navigation component in src/components/Navigation.js for routing between album list and album detail views
- [ ] T031 [P] [US1] Create component styles in src/styles/components/AlbumCard.css
- [ ] T032 [P] [US1] Create component styles in src/styles/components/AlbumList.css
- [ ] T033 [P] [US1] Create component styles in src/styles/components/PhotoTile.css
- [ ] T034 [P] [US1] Create component styles in src/styles/components/PhotoGrid.css
- [ ] T035 [US1] Wire up AlbumList to AlbumService in main.js with click handlers for navigation
- [ ] T036 [US1] Wire up PhotoGrid to PhotoService with album selection state management
- [ ] T037 [US1] Implement Intersection Observer for lazy loading photo tiles in PhotoGrid
- [ ] T038 [US1] Add error handling for missing albums and photos with user-friendly messages
- [ ] T039 [US1] Add loading states with skeleton screens for photo loading
- [ ] T040 [US1] Write integration test for album viewing flow in tests/integration/album-viewing.test.js
- [ ] T041 [US1] Write E2E test for viewing photos in album in tests/e2e/photo-viewing.test.js

**Checkpoint**: At this point, User Story 1 should be fully functional - users can view albums and photos with navigation

---

## Phase 4: User Story 2 - Create and Organize Albums (Priority: P2)

**Goal**: Enable users to create new albums, add photos to albums, and see albums grouped by date on main page

**Independent Test**: Create new album with date, add photos via file selection, verify album appears on main page grouped by date with photos visible in album view

### Implementation for User Story 2

- [ ] T042 [P] [US2] Implement AlbumService.createAlbum() method in src/services/AlbumService.js with validation
- [ ] T043 [P] [US2] Implement AlbumService.getAlbumsGroupedByDate() method in src/services/AlbumService.js for date-based grouping
- [ ] T044 [P] [US2] Implement PhotoService.addPhotos() method in src/services/PhotoService.js with file validation and storage quota checks
- [ ] T045 [P] [US2] Implement PhotoService.validatePhotoFiles() method in src/services/PhotoService.js for file type and size validation
- [ ] T046 [P] [US2] Implement PhotoService.checkStorageQuota() method in src/services/PhotoService.js with 10GB limit enforcement
- [ ] T047 [US2] Implement FileService.selectFiles() method with File System Access API and fallback to file input
- [ ] T048 [US2] Implement FileService.generateThumbnail() method using Canvas API for thumbnail generation
- [ ] T049 [US2] Implement FileService.storeFileHandle() and FileService.storeThumbnail() methods for IndexedDB persistence
- [ ] T050 [US2] Create DateGroup component in src/components/DateGroup.js for visual grouping of albums by year-month
- [ ] T051 [US2] Update AlbumList component to use date grouping with month headers
- [ ] T052 [US2] Create AlbumForm component in src/components/AlbumForm.js for album creation with title and date inputs
- [ ] T053 [US2] Create PhotoUpload component in src/components/PhotoUpload.js for file selection and upload progress
- [ ] T054 [P] [US2] Create component styles in src/styles/components/DateGroup.css
- [ ] T055 [P] [US2] Create component styles in src/styles/components/AlbumForm.css
- [ ] T056 [P] [US2] Create component styles in src/styles/components/PhotoUpload.css
- [ ] T057 [US2] Wire up AlbumForm to AlbumService.createAlbum() with form submission handling
- [ ] T058 [US2] Wire up PhotoUpload to PhotoService.addPhotos() with validation and quota checking
- [ ] T059 [US2] Implement thumbnail generation workflow: select file → validate → generate thumbnail → store handle and thumbnail
- [ ] T060 [US2] Add storage quota warning UI at 80% capacity (8GB) in PhotoUpload component
- [ ] T061 [US2] Add error handling for file validation failures (unsupported format, too large) with clear error messages
- [ ] T062 [US2] Add browser compatibility detection and fallback notice for File System Access API
- [ ] T063 [US2] Update storage_quota table atomically with photo additions using database transactions
- [ ] T064 [US2] Write integration test for album creation and photo addition in tests/integration/album-creation.test.js
- [ ] T065 [US2] Write integration test for storage quota enforcement in tests/integration/storage-quota.test.js
- [ ] T066 [US2] Write E2E test for create album and add photos flow in tests/e2e/album-creation.test.js

**Checkpoint**: At this point, User Stories 1 AND 2 should both work - users can create albums, add photos, and view them organized by date

---

## Phase 5: User Story 3 - Reorganize Albums via Drag and Drop (Priority: P3)

**Goal**: Enable users to reorganize albums on main page by dragging and dropping them into different positions with persistent custom order

**Independent Test**: Create multiple albums, drag an album to a new position, verify visual feedback during drag, verify position persists after page reload

### Implementation for User Story 3

- [ ] T067 [P] [US3] Implement AlbumService.updateAlbumOrder() method in src/services/AlbumService.js for batch display_order updates
- [ ] T068 [P] [US3] Implement AlbumService.getAlbums() sorting with custom display_order support
- [ ] T069 [US3] Create DragDropManager component in src/components/DragDropManager.js using HTML Drag and Drop API
- [ ] T070 [US3] Add drag event handlers (dragstart, dragover, drop, dragend) to AlbumCard component
- [ ] T071 [US3] Implement drag visual feedback with custom drag ghost image and drop zone indicators
- [ ] T072 [US3] Implement drop position calculation and visual preview during drag in AlbumList
- [ ] T073 [US3] Wire up drag-drop completion to AlbumService.updateAlbumOrder() with database persistence
- [ ] T074 [US3] Add GPU-accelerated CSS transforms for smooth drag animations using requestAnimationFrame
- [ ] T075 [US3] Implement keyboard navigation support (space/enter to pick up, arrow keys to move, space/enter to drop)
- [ ] T076 [US3] Add throttling to prevent excessive database writes during drag operations
- [ ] T077 [P] [US3] Create drag-drop styles in src/styles/components/DragDrop.css with drop zone indicators
- [ ] T078 [US3] Update AlbumList to respect custom display_order when not grouping by date
- [ ] T079 [US3] Add toggle between date-grouped view and custom order view in Navigation
- [ ] T080 [US3] Test drag-drop persistence across page reloads
- [ ] T081 [US3] Add accessibility attributes (aria-grabbed, aria-dropeffect) for screen readers
- [ ] T082 [US3] Write integration test for album reordering persistence in tests/integration/album-reordering.test.js
- [ ] T083 [US3] Write E2E test for drag-drop album reorganization in tests/e2e/drag-drop.test.js

**Checkpoint**: All user stories should now be independently functional - complete photo album organizer with viewing, creation, and reorganization

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories and production readiness

- [ ] T084 [P] Implement album deletion in AlbumService.deleteAlbum() with cascade delete of photos
- [ ] T085 [P] Implement photo deletion in PhotoService.removePhoto() with storage quota updates
- [ ] T086 [P] Implement album cover photo selection in AlbumService.setAlbumCover()
- [ ] T087 [P] Add album statistics display (photo count, total size) using AlbumService.getAlbumStats()
- [ ] T088 [P] Add global statistics display (album count, storage usage) using AlbumService.getGlobalStats()
- [ ] T089 Add settings page component in src/components/Settings.js for storage management
- [ ] T090 Implement thumbnail regeneration functionality for missing thumbnails
- [ ] T091 Add file handle verification on app startup with permission re-request flow
- [ ] T092 Implement empty state UI for albums with no photos
- [ ] T093 Implement empty state UI for main page with no albums
- [ ] T094 Add confirmation dialogs for destructive actions (delete album, delete photo)
- [ ] T095 Optimize photo grid rendering performance for 100+ photos with virtual scrolling improvements
- [ ] T096 Add responsive design breakpoints for mobile, tablet, and desktop views
- [ ] T097 Implement ARIA labels and keyboard navigation throughout application
- [ ] T098 Add memory management for object URLs (revoke when no longer needed)
- [ ] T099 Implement service worker for offline capability (optional enhancement)
- [ ] T100 Add export database functionality for backup in Settings
- [ ] T101 Add database schema version tracking and migration system
- [ ] T102 [P] Write unit tests for Album model validation in tests/unit/models/Album.test.js
- [ ] T103 [P] Write unit tests for Photo model validation in tests/unit/models/Photo.test.js
- [ ] T104 [P] Write unit tests for validation utilities in tests/unit/utils/validation.test.js
- [ ] T105 [P] Write unit tests for date utilities in tests/unit/utils/dateUtils.test.js
- [ ] T106 [P] Write unit tests for image utilities in tests/unit/utils/imageUtils.test.js
- [ ] T107 [P] Write unit tests for AlbumService in tests/unit/services/AlbumService.test.js
- [ ] T108 [P] Write unit tests for PhotoService in tests/unit/services/PhotoService.test.js
- [ ] T109 Run linter and fix all linting errors
- [ ] T110 Format all code with Prettier
- [ ] T111 Test browser compatibility in Chrome 86+, Edge 86+, Firefox, Safari
- [ ] T112 Run quickstart.md validation scenarios
- [ ] T113 Achieve 80%+ test coverage with c8
- [ ] T114 Optimize production build size (code splitting, lazy loading)
- [ ] T115 Add loading performance monitoring (initial load, navigation, photo rendering)
- [ ] T116 Update documentation in specs/001-photo-album-organizer/ with any design changes
- [ ] T117 Create README.md with setup instructions and features overview
- [ ] T118 Build production bundle and verify functionality

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3-5)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Phase 6)**: Depends on all user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - Enhances US1 but independently testable
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - Enhances US1/US2 organization but independently testable

### Within Each User Story

- Service methods before components that use them
- Components before component styles (though styles can be parallel)
- Core implementation before integration and E2E tests
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- Service methods within a story marked [P] can run in parallel (different services)
- Component styles marked [P] can run in parallel (different files)
- Unit tests marked [P] can run in parallel (different test files)

---

## Parallel Example: User Story 1

```bash
# Launch all service methods for User Story 1 together:
Task T022: "Implement AlbumService.getAlbums() method in src/services/AlbumService.js"
Task T023: "Implement AlbumService.getAlbum() method in src/services/AlbumService.js"
Task T024: "Implement PhotoService.getPhotosInAlbum() method in src/services/PhotoService.js"
Task T025: "Implement PhotoService.getPhotoThumbnail() method in src/services/PhotoService.js"

# Launch all component styles for User Story 1 together:
Task T031: "Create component styles in src/styles/components/AlbumCard.css"
Task T032: "Create component styles in src/styles/components/AlbumList.css"
Task T033: "Create component styles in src/styles/components/PhotoTile.css"
Task T034: "Create component styles in src/styles/components/PhotoGrid.css"
```

---

## Parallel Example: User Story 2

```bash
# Launch all service methods for User Story 2 together:
Task T042: "Implement AlbumService.createAlbum() method in src/services/AlbumService.js"
Task T043: "Implement AlbumService.getAlbumsGroupedByDate() method in src/services/AlbumService.js"
Task T044: "Implement PhotoService.addPhotos() method in src/services/PhotoService.js"
Task T045: "Implement PhotoService.validatePhotoFiles() method in src/services/PhotoService.js"
Task T046: "Implement PhotoService.checkStorageQuota() method in src/services/PhotoService.js"

# Launch all component styles for User Story 2 together:
Task T054: "Create component styles in src/styles/components/DateGroup.css"
Task T055: "Create component styles in src/styles/components/AlbumForm.css"
Task T056: "Create component styles in src/styles/components/PhotoUpload.css"
```

---

## Parallel Example: Foundational Phase

```bash
# Launch all utility implementations together:
Task T013: "Create validation utilities in src/utils/validation.js"
Task T014: "Create date utilities in src/utils/dateUtils.js"
Task T015: "Create image utilities in src/utils/imageUtils.js"

# Launch all test files together after services are implemented:
Task T020: "Test DatabaseService initialization in tests/unit/services/DatabaseService.test.js"
Task T021: "Test FileService in tests/unit/services/FileService.test.js"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup (T001-T009)
2. Complete Phase 2: Foundational (T010-T021) - CRITICAL - blocks all stories
3. Complete Phase 3: User Story 1 (T022-T041)
4. **STOP and VALIDATE**: Test User Story 1 independently - can view albums and photos with navigation
5. Deploy/demo if ready - basic photo album viewer is functional

### Incremental Delivery

1. Complete Setup + Foundational (T001-T021) → Foundation ready
2. Add User Story 1 (T022-T041) → Test independently → Deploy/Demo (MVP! - Photo Viewer)
3. Add User Story 2 (T042-T066) → Test independently → Deploy/Demo (Full Organizer - Create & Add Photos)
4. Add User Story 3 (T067-T083) → Test independently → Deploy/Demo (Enhanced UX - Drag & Drop)
5. Add Polish (T084-T118) → Production ready
6. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together (T001-T021)
2. Once Foundational is done:
   - Developer A: User Story 1 (T022-T041)
   - Developer B: User Story 2 (T042-T066)
   - Developer C: User Story 3 (T067-T083)
3. Stories complete and integrate independently
4. Team completes Polish together (T084-T118)

---

## Notes

- [P] tasks = different files or independent operations, no dependencies
- [Story] label (US1, US2, US3) maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Tests are integration/E2E only (no TDD approach specified)
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Total storage limit: 10GB across all photos
- Maximum photo size: 50MB per photo
- Supported formats: JPEG, PNG, GIF, WebP
- Browser targets: Chrome 86+/Edge 86+ (full), Firefox/Safari (fallback mode)
