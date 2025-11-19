# Data Model: Photo Album Organizer

**Feature**: Photo Album Organizer  
**Date**: 2025-11-19  
**Purpose**: Define entities, relationships, and validation rules

## Overview

The application uses SQLite (via sql.js) for metadata storage and File System Access API for image references. No actual image data is stored in the database - only file handles and metadata.

## Entities

### Album

Represents a collection of photos with an associated date.

**Fields**:
- `id` (TEXT, PRIMARY KEY): UUID v4 identifier
- `title` (TEXT, NOT NULL): Album display name (1-100 characters)
- `date` (TEXT, NOT NULL): ISO 8601 date (YYYY-MM-DD)
- `description` (TEXT, NULLABLE): Optional album description (0-500 characters)
- `cover_photo_id` (TEXT, NULLABLE, FOREIGN KEY): Reference to Photo.id for album cover
- `display_order` (INTEGER, NOT NULL, DEFAULT 0): Custom sort order for drag-drop
- `created_at` (TEXT, NOT NULL): ISO 8601 timestamp of creation
- `updated_at` (TEXT, NOT NULL): ISO 8601 timestamp of last modification

**Constraints**:
- `title` must be 1-100 characters
- `date` must be valid ISO 8601 date
- `description` maximum 500 characters
- `display_order` used for custom sorting (0 = newest, higher = older in custom order)

**Indexes**:
- PRIMARY KEY on `id`
- INDEX on `date` for date grouping queries
- INDEX on `display_order` for sorting

**Validation Rules**:
- Title required, trimmed, 1-100 chars
- Date must be valid, not in future
- Cover photo must exist in album if specified
- Display order cannot be negative

### Photo

Represents an individual image with metadata and file reference.

**Fields**:
- `id` (TEXT, PRIMARY KEY): UUID v4 identifier
- `album_id` (TEXT, NOT NULL, FOREIGN KEY): Reference to Album.id
- `filename` (TEXT, NOT NULL): Original filename with extension
- `file_handle_id` (TEXT, NOT NULL): IndexedDB key for File System Access API handle
- `file_size` (INTEGER, NOT NULL): Size in bytes (max 52,428,800 = 50MB)
- `mime_type` (TEXT, NOT NULL): MIME type (image/jpeg, image/png, image/gif, image/webp)
- `width` (INTEGER, NULLABLE): Image width in pixels
- `height` (INTEGER, NULLABLE): Image height in pixels
- `thumbnail_blob_id` (TEXT, NULLABLE): IndexedDB key for thumbnail Blob
- `added_at` (TEXT, NOT NULL): ISO 8601 timestamp when added to album
- `display_order` (INTEGER, NOT NULL, DEFAULT 0): Order within album (0 = first)

**Constraints**:
- `file_size` must be ≤ 52,428,800 bytes (50MB)
- `mime_type` must be one of: image/jpeg, image/png, image/gif, image/webp
- `width` and `height` must be positive integers if present
- `display_order` used for positioning within album

**Indexes**:
- PRIMARY KEY on `id`
- INDEX on `album_id` for album photo queries
- INDEX on `display_order` within album for sorting

**Validation Rules**:
- Album must exist
- Filename required, max 255 characters
- File size must be > 0 and ≤ 50MB
- MIME type must be supported format
- Dimensions must be positive if provided

### StorageQuota

Tracks total storage usage to enforce 10GB limit.

**Fields**:
- `id` (INTEGER, PRIMARY KEY): Always 1 (singleton pattern)
- `total_bytes` (INTEGER, NOT NULL, DEFAULT 0): Total bytes of all photos
- `photo_count` (INTEGER, NOT NULL, DEFAULT 0): Total number of photos
- `last_updated` (TEXT, NOT NULL): ISO 8601 timestamp of last update

**Constraints**:
- `total_bytes` must not exceed 10,737,418,240 (10GB)
- `photo_count` must match COUNT(*) from Photo table
- Only one row allowed (id=1)

**Validation Rules**:
- Enforce 10GB limit before adding photos
- Update atomically with photo additions/deletions
- Warn user at 80% capacity (8GB)

## Relationships

```
Album 1---* Photo
  |
  └─── cover_photo_id ───> Photo.id (optional, one photo as cover)

StorageQuota 1 (singleton, tracks all photos)
```

**Cardinality**:
- One Album has many Photos (1:N)
- One Photo belongs to exactly one Album
- One Album may have one Photo as cover (optional 1:1)
- Photos cannot exist without an Album (cascading delete)

## State Transitions

### Album Lifecycle

```
[Created] → [Active] → [Deleted]
    ↓
[Empty] ⇄ [Has Photos]
```

**States**:
- **Created**: Album exists with no photos
- **Has Photos**: Album contains one or more photos
- **Deleted**: Album removed (cascade deletes photos)

**Transitions**:
- Create album → Created state
- Add first photo → Has Photos state
- Remove all photos → Empty state
- Delete album → Deleted state (cascade delete photos)

### Photo Lifecycle

```
[Selected] → [Validating] → [Added] → [Removed]
                ↓
            [Rejected]
```

**States**:
- **Selected**: User selects file via File System Access API
- **Validating**: Checking file type, size, format
- **Rejected**: Validation failed (wrong type, too large)
- **Added**: Photo successfully added to album
- **Removed**: Photo removed from album

**Transitions**:
- Select file → Validating
- Validation pass → Added (create Photo record)
- Validation fail → Rejected (show error, no record)
- User removes → Removed (delete Photo record)

## Database Schema (SQLite)

```sql
-- Albums table
CREATE TABLE albums (
    id TEXT PRIMARY KEY,
    title TEXT NOT NULL CHECK(length(trim(title)) BETWEEN 1 AND 100),
    date TEXT NOT NULL,
    description TEXT CHECK(length(description) <= 500),
    cover_photo_id TEXT,
    display_order INTEGER NOT NULL DEFAULT 0 CHECK(display_order >= 0),
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    FOREIGN KEY (cover_photo_id) REFERENCES photos(id) ON DELETE SET NULL
);

CREATE INDEX idx_albums_date ON albums(date DESC);
CREATE INDEX idx_albums_display_order ON albums(display_order ASC);

-- Photos table
CREATE TABLE photos (
    id TEXT PRIMARY KEY,
    album_id TEXT NOT NULL,
    filename TEXT NOT NULL CHECK(length(filename) <= 255),
    file_handle_id TEXT NOT NULL,
    file_size INTEGER NOT NULL CHECK(file_size > 0 AND file_size <= 52428800),
    mime_type TEXT NOT NULL CHECK(mime_type IN ('image/jpeg', 'image/png', 'image/gif', 'image/webp')),
    width INTEGER CHECK(width > 0),
    height INTEGER CHECK(height > 0),
    thumbnail_blob_id TEXT,
    added_at TEXT NOT NULL,
    display_order INTEGER NOT NULL DEFAULT 0 CHECK(display_order >= 0),
    FOREIGN KEY (album_id) REFERENCES albums(id) ON DELETE CASCADE
);

CREATE INDEX idx_photos_album_id ON photos(album_id);
CREATE INDEX idx_photos_album_order ON photos(album_id, display_order ASC);

-- Storage quota tracking (singleton)
CREATE TABLE storage_quota (
    id INTEGER PRIMARY KEY CHECK(id = 1),
    total_bytes INTEGER NOT NULL DEFAULT 0 CHECK(total_bytes >= 0 AND total_bytes <= 10737418240),
    photo_count INTEGER NOT NULL DEFAULT 0 CHECK(photo_count >= 0),
    last_updated TEXT NOT NULL
);

-- Initialize storage quota
INSERT INTO storage_quota (id, total_bytes, photo_count, last_updated)
VALUES (1, 0, 0, datetime('now'));
```

## IndexedDB Schema

Used for storing File System Access API handles and thumbnail Blobs.

**Object Stores**:

1. **fileHandles**
   - Key: `file_handle_id` (TEXT, from Photo table)
   - Value: FileSystemFileHandle object
   - Purpose: Persistent access to user's image files

2. **thumbnails**
   - Key: `thumbnail_blob_id` (TEXT, from Photo table)
   - Value: Blob object (resized JPEG thumbnail)
   - Purpose: Fast loading for tile view

3. **sqliteDB**
   - Key: "database"
   - Value: Uint8Array (sql.js database file)
   - Purpose: Persist SQLite database between sessions

## Data Validation

### Album Validation

```javascript
function validateAlbum(album) {
    const errors = [];
    
    // Title validation
    if (!album.title || album.title.trim().length === 0) {
        errors.push('Title is required');
    }
    if (album.title.trim().length > 100) {
        errors.push('Title must be 100 characters or less');
    }
    
    // Date validation
    const date = new Date(album.date);
    if (isNaN(date.getTime())) {
        errors.push('Invalid date format');
    }
    if (date > new Date()) {
        errors.push('Date cannot be in the future');
    }
    
    // Description validation
    if (album.description && album.description.length > 500) {
        errors.push('Description must be 500 characters or less');
    }
    
    return errors;
}
```

### Photo Validation

```javascript
function validatePhoto(file) {
    const errors = [];
    const MAX_SIZE = 50 * 1024 * 1024; // 50MB
    const ALLOWED_TYPES = ['image/jpeg', 'image/png', 'image/gif', 'image/webp'];
    
    // File type validation
    if (!ALLOWED_TYPES.includes(file.type)) {
        errors.push(`Unsupported file type: ${file.type}. Allowed: JPEG, PNG, GIF, WebP`);
    }
    
    // File size validation
    if (file.size > MAX_SIZE) {
        errors.push(`File too large: ${(file.size / 1024 / 1024).toFixed(1)}MB. Maximum: 50MB`);
    }
    if (file.size === 0) {
        errors.push('File is empty');
    }
    
    return errors;
}

async function validateStorageQuota(newPhotoSize, currentTotal) {
    const MAX_TOTAL = 10 * 1024 * 1024 * 1024; // 10GB
    const WARN_THRESHOLD = 0.8 * MAX_TOTAL; // 8GB
    
    if (currentTotal + newPhotoSize > MAX_TOTAL) {
        throw new Error(`Storage limit exceeded. Total: ${(currentTotal / 1024 / 1024 / 1024).toFixed(2)}GB, Maximum: 10GB`);
    }
    
    if (currentTotal + newPhotoSize > WARN_THRESHOLD) {
        console.warn(`Storage warning: ${((currentTotal / MAX_TOTAL) * 100).toFixed(0)}% used`);
    }
}
```

## Query Patterns

### Common Queries

```sql
-- Get all albums sorted by custom order
SELECT * FROM albums ORDER BY display_order ASC, date DESC;

-- Get albums grouped by year-month
SELECT 
    strftime('%Y-%m', date) as year_month,
    COUNT(*) as album_count
FROM albums
GROUP BY year_month
ORDER BY year_month DESC;

-- Get all photos in an album
SELECT * FROM photos 
WHERE album_id = ? 
ORDER BY display_order ASC;

-- Get album with photo count
SELECT 
    a.*,
    COUNT(p.id) as photo_count,
    COALESCE(SUM(p.file_size), 0) as total_size
FROM albums a
LEFT JOIN photos p ON a.album_id = p.album_id
WHERE a.id = ?
GROUP BY a.id;

-- Get current storage usage
SELECT total_bytes, photo_count FROM storage_quota WHERE id = 1;

-- Update album display order (after drag-drop)
UPDATE albums SET display_order = ?, updated_at = datetime('now') WHERE id = ?;
```

## Migration Strategy

Initial schema is version 1. Future migrations stored in `src/migrations/`:

- `001_initial_schema.sql` - Create tables
- `002_add_indexes.sql` - Add performance indexes
- Future migrations numbered sequentially

Track current version in `schema_version` table.

## Data Integrity Rules

1. **Cascading Deletes**: Deleting album deletes all photos
2. **Storage Quota**: Always updated atomically with photo operations
3. **Cover Photo**: Set to NULL if cover photo deleted
4. **File Handles**: Never delete from IndexedDB while Photo record exists
5. **Thumbnails**: Can be regenerated if missing, not critical
6. **Date Consistency**: Album date immutable after creation (avoid re-grouping)
