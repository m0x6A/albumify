# Quickstart Guide: Photo Album Organizer

**Feature**: Photo Album Organizer  
**For**: Developers implementing this feature  
**Last Updated**: 2025-11-19

## Overview

Local-first photo album organizer built with vanilla JavaScript, Vite, and SQLite. Images stay on user's filesystem, metadata in browser database.

## Prerequisites

- Node.js 18+ and npm
- Modern browser (Chrome 86+, Edge 86+ recommended for full features)
- Basic knowledge of JavaScript ES2022+, HTML5, CSS3

## Quick Start

### 1. Setup Project

```bash
# Clone repository (if not already)
cd /path/to/Albumify

# Install dependencies
npm install

# Start development server
npm run dev
```

### 2. Project Structure

```
src/
├── models/          # Data entities (Album, Photo)
├── services/        # Business logic (DatabaseService, AlbumService, PhotoService, FileService)
├── components/      # UI components (AlbumList, PhotoGrid, DragDropManager)
├── utils/           # Helpers (validation, imageUtils, dateUtils)
├── styles/          # CSS files
└── main.js          # App entry point

specs/001-photo-album-organizer/
├── plan.md          # This implementation plan
├── research.md      # Technology decisions
├── data-model.md    # Database schema & entities
├── contracts/       # Service interfaces
└── quickstart.md    # This guide
```

### 3. Key Technologies

| Technology | Purpose | Version |
|-----------|---------|---------|
| Vite | Build tool & dev server | 5.x |
| sql.js | SQLite in browser (WASM) | 1.10+ |
| Vitest | Unit/integration testing | 1.x |
| Playwright | E2E testing | 1.x |
| ESLint | Linting | 8.x |
| Prettier | Code formatting | 3.x |

### 4. Development Workflow

```bash
# Run linter
npm run lint

# Run tests
npm test

# Run tests in watch mode
npm run test:watch

# Run E2E tests
npm run test:e2e

# Build for production
npm run build

# Preview production build
npm run preview
```

## Architecture Overview

### Data Flow

```
User Action
    ↓
Component (UI)
    ↓
Service Layer (AlbumService/PhotoService)
    ↓
DatabaseService (SQLite) + FileService (File System Access API)
    ↓
Storage (IndexedDB + User's Filesystem)
```

### Key Services

1. **DatabaseService**: SQLite operations, transactions, persistence
2. **FileService**: File System Access API, file handles, thumbnails
3. **AlbumService**: Album CRUD, organization, statistics
4. **PhotoService**: Photo management, validation, storage quota

### Component Architecture

- **AlbumList**: Main page showing albums grouped by date
- **AlbumCard**: Individual album display with cover photo
- **PhotoGrid**: Tile-based photo viewer (virtual scrolling)
- **PhotoTile**: Single photo thumbnail with lazy loading
- **DragDropManager**: Drag-and-drop handler for album reordering
- **Navigation**: App routing between views

## Implementation Steps

### Phase 1: Database Setup

1. Initialize sql.js with IndexedDB persistence
2. Create schema (albums, photos, storage_quota tables)
3. Implement DatabaseService wrapper
4. Write unit tests for database operations

**Files**: `src/services/DatabaseService.js`, `tests/unit/services/DatabaseService.test.js`

### Phase 2: File Handling

1. Implement FileService with File System Access API
2. Add feature detection + fallback to file input
3. Implement thumbnail generation with Canvas API
4. Store file handles and thumbnails in IndexedDB

**Files**: `src/services/FileService.js`, `tests/unit/services/FileService.test.js`

### Phase 3: Album Management

1. Implement Album model with validation
2. Create AlbumService for CRUD operations
3. Implement date grouping logic
4. Add album statistics queries

**Files**: `src/models/Album.js`, `src/services/AlbumService.js`, `src/utils/dateUtils.js`

### Phase 4: Photo Management

1. Implement Photo model with validation
2. Create PhotoService for CRUD operations
3. Implement storage quota tracking
4. Add batch photo operations

**Files**: `src/models/Photo.js`, `src/services/PhotoService.js`, `src/utils/validation.js`

### Phase 5: UI Components

1. Create AlbumList component (main page)
2. Implement AlbumCard with cover photo
3. Create PhotoGrid with virtual scrolling
4. Implement PhotoTile with lazy loading

**Files**: `src/components/*.js`, `src/styles/components/*.css`

### Phase 6: Drag & Drop

1. Implement DragDropManager for albums
2. Add visual feedback (drag ghost, drop zones)
3. Persist order changes to database
4. Add keyboard navigation support

**Files**: `src/components/DragDropManager.js`

### Phase 7: Integration & Polish

1. Wire up components with services
2. Implement navigation between views
3. Add error handling and user feedback
4. Implement loading states
5. Write E2E tests for critical flows

## Testing Strategy

### Unit Tests (70% of tests)

- Models: validation logic
- Services: CRUD operations, business logic
- Utils: validation, date grouping, image utilities

```javascript
// Example: Album validation test
import { describe, it, expect } from 'vitest';
import { Album } from '@/models/Album';

describe('Album', () => {
    it('should validate title length', () => {
        const album = new Album({ title: '', date: '2025-01-01' });
        expect(album.validate()).toContain('Title is required');
    });
});
```

### Integration Tests (20% of tests)

- DatabaseService + sql.js
- FileService + IndexedDB
- AlbumService + DatabaseService
- PhotoService + DatabaseService + FileService

```javascript
// Example: Album creation integration test
import { describe, it, expect, beforeEach } from 'vitest';
import { DatabaseService } from '@/services/DatabaseService';
import { AlbumService } from '@/services/AlbumService';

describe('AlbumService Integration', () => {
    let db, albumService;
    
    beforeEach(async () => {
        db = new DatabaseService();
        await db.init();
        albumService = new AlbumService(db);
    });
    
    it('should create album and persist to database', async () => {
        const album = await albumService.createAlbum({
            title: 'Test Album',
            date: '2025-01-01'
        });
        
        const retrieved = await albumService.getAlbum(album.id);
        expect(retrieved.title).toBe('Test Album');
    });
});
```

### E2E Tests (10% of tests)

- Create album and add photos
- View photos in album
- Drag-drop album reordering
- Delete album

```javascript
// Example: Create album E2E test
import { test, expect } from '@playwright/test';

test('user can create album and add photos', async ({ page }) => {
    await page.goto('/');
    
    // Create album
    await page.click('[data-testid="create-album-btn"]');
    await page.fill('[data-testid="album-title"]', 'Vacation 2025');
    await page.fill('[data-testid="album-date"]', '2025-06-15');
    await page.click('[data-testid="submit-album"]');
    
    // Verify album appears
    await expect(page.locator('text=Vacation 2025')).toBeVisible();
    
    // Add photos (note: mocking file picker in test)
    // ... test continues
});
```

## Common Tasks

### Add a New Service

1. Create service file in `src/services/`
2. Define interface in `specs/001-photo-album-organizer/contracts/`
3. Implement service with JSDoc comments
4. Write unit tests
5. Write integration tests if needed

### Add a New Component

1. Create component file in `src/components/`
2. Create corresponding CSS in `src/styles/components/`
3. Export from component file
4. Import and use in parent component
5. Write component tests

### Modify Database Schema

1. Create migration file in `src/migrations/`
2. Update data-model.md documentation
3. Update DatabaseService.migrate() method
4. Test migration with existing data

### Add New Photo Format Support

1. Update validation in `src/utils/validation.js`
2. Add MIME type to Photo model constraints
3. Update data-model.md
4. Add test cases for new format

## Browser Compatibility

### Full Support (Recommended)
- Chrome 86+
- Edge 86+
- Features: File System Access API, IndexedDB, SQLite (WASM)

### Partial Support (Fallback Mode)
- Firefox (latest)
- Safari 15+
- Features: File input fallback, IndexedDB, SQLite (WASM)
- Limitation: Photos must be re-selected after browser restart

### Feature Detection

```javascript
// Check File System Access API support
if ('showOpenFilePicker' in window) {
    // Full feature support
    console.log('Using File System Access API');
} else {
    // Fallback to file input
    console.log('Falling back to file input');
}
```

## Performance Guidelines

1. **Lazy Loading**: Use Intersection Observer for photo tiles
2. **Virtual Scrolling**: Load only visible tiles (30-50 at a time)
3. **Thumbnail Sizes**: Generate 300px thumbnails (600px for retina)
4. **Batch Operations**: Use transactions for multiple database writes
5. **Debouncing**: Throttle drag-drop updates to prevent excessive writes
6. **Memory Management**: Revoke object URLs when no longer needed

## Debugging Tips

### Database Issues

```javascript
// Export database for inspection
const db = await databaseService.export();
const blob = new Blob([db]);
const url = URL.createObjectURL(blob);
// Download and inspect with SQLite viewer
```

### File Handle Issues

```javascript
// Check if handle is still valid
const isValid = await fileService.verifyAccess(handle);
if (!isValid) {
    // Re-request permission or re-select file
}
```

### Storage Quota Issues

```javascript
// Check current usage
const usage = await photoService.getStorageUsage();
console.log(`${usage.percentUsed}% of 10GB used`);
```

## Resources

- [File System Access API Docs](https://developer.mozilla.org/en-US/docs/Web/API/File_System_Access_API)
- [sql.js Documentation](https://sql.js.org/)
- [Vite Documentation](https://vitejs.dev/)
- [Vitest Documentation](https://vitest.dev/)
- [Playwright Documentation](https://playwright.dev/)

## Next Steps

After completing Phase 1 design:
1. Run `/speckit.tasks` to generate task breakdown
2. Begin implementation following the phases above
3. Maintain test coverage above 80%
4. Update documentation as design evolves

## Support

For questions or issues:
1. Check contracts/ for service interfaces
2. Review data-model.md for database schema
3. Consult research.md for technology decisions
4. Refer to constitution.md for quality standards
