# AlbumService Contract

**Purpose**: Business logic for album management operations

## Interface

### Album CRUD

```javascript
/**
 * Create a new album
 * @param {Object} albumData - Album properties
 * @param {string} albumData.title - Album title
 * @param {string} albumData.date - ISO 8601 date (YYYY-MM-DD)
 * @param {string} [albumData.description] - Optional description
 * @returns {Promise<Album>} Created album object
 * @throws {ValidationError} If data invalid
 * @throws {Error} If creation fails
 */
async createAlbum(albumData)

/**
 * Get album by ID
 * @param {string} albumId - Album UUID
 * @returns {Promise<Album>} Album object
 * @throws {NotFoundError} If album doesn't exist
 */
async getAlbum(albumId)

/**
 * Get all albums with optional filtering
 * @param {Object} options - Query options
 * @param {string} [options.sortBy] - 'date' | 'custom' (display_order)
 * @param {string} [options.order] - 'asc' | 'desc'
 * @param {string} [options.fromDate] - Filter from date (ISO 8601)
 * @param {string} [options.toDate] - Filter to date (ISO 8601)
 * @returns {Promise<Array<Album>>} Array of albums
 */
async getAlbums(options = {})

/**
 * Get albums grouped by year-month
 * @returns {Promise<Object>} Map of year-month -> albums array
 * @example { "2025-11": [album1, album2], "2025-10": [album3] }
 */
async getAlbumsGroupedByDate()

/**
 * Update album
 * @param {string} albumId - Album UUID
 * @param {Object} updates - Fields to update
 * @returns {Promise<Album>} Updated album
 * @throws {NotFoundError} If album doesn't exist
 * @throws {ValidationError} If updates invalid
 */
async updateAlbum(albumId, updates)

/**
 * Delete album and all its photos
 * @param {string} albumId - Album UUID
 * @returns {Promise<void>}
 * @throws {NotFoundError} If album doesn't exist
 */
async deleteAlbum(albumId)
```

### Album Organization

```javascript
/**
 * Update display order after drag-drop
 * @param {Array<{id: string, order: number}>} orderUpdates - New orders for albums
 * @returns {Promise<void>}
 * @throws {Error} If update fails
 */
async updateAlbumOrder(orderUpdates)

/**
 * Set album cover photo
 * @param {string} albumId - Album UUID
 * @param {string} photoId - Photo UUID to use as cover
 * @returns {Promise<void>}
 * @throws {NotFoundError} If album or photo doesn't exist
 * @throws {ValidationError} If photo not in this album
 */
async setAlbumCover(albumId, photoId)

/**
 * Remove album cover (reset to null)
 * @param {string} albumId - Album UUID
 * @returns {Promise<void>}
 */
async removeAlbumCover(albumId)
```

### Album Statistics

```javascript
/**
 * Get album statistics
 * @param {string} albumId - Album UUID
 * @returns {Promise<Object>} Statistics object
 * @property {number} photoCount - Number of photos
 * @property {number} totalSize - Total size in bytes
 * @property {string|null} oldestPhoto - ISO 8601 date of oldest photo
 * @property {string|null} newestPhoto - ISO 8601 date of newest photo
 */
async getAlbumStats(albumId)

/**
 * Get overall statistics
 * @returns {Promise<Object>} Global statistics
 * @property {number} albumCount - Total albums
 * @property {number} photoCount - Total photos
 * @property {number} totalSize - Total size in bytes
 * @property {number} remainingStorage - Bytes remaining until 10GB limit
 */
async getGlobalStats()
```

## Data Types

### Album

```typescript
interface Album {
    id: string;              // UUID
    title: string;           // 1-100 chars
    date: string;            // ISO 8601 date
    description?: string;    // 0-500 chars
    coverPhotoId?: string;   // Photo UUID or null
    displayOrder: number;    // Custom sort order
    createdAt: string;       // ISO 8601 timestamp
    updatedAt: string;       // ISO 8601 timestamp
}
```

## Usage Example

```javascript
const albumService = new AlbumService(databaseService);

// Create album
const album = await albumService.createAlbum({
    title: 'Summer Vacation 2025',
    date: '2025-06-15',
    description: 'Trip to the beach'
});

// Get albums grouped by date
const grouped = await albumService.getAlbumsGroupedByDate();
// { "2025-06": [album], ... }

// Update drag-drop order
await albumService.updateAlbumOrder([
    { id: 'album-uuid-1', order: 0 },
    { id: 'album-uuid-2', order: 1 },
    { id: 'album-uuid-3', order: 2 }
]);

// Get statistics
const stats = await albumService.getAlbumStats(album.id);
console.log(`${stats.photoCount} photos, ${stats.totalSize} bytes`);

// Delete album
await albumService.deleteAlbum(album.id);
```

## Error Handling

### ValidationError
- Thrown for invalid input data
- Contains `field` and `message` properties
- Example: `{ field: 'title', message: 'Title is required' }`

### NotFoundError
- Thrown when entity doesn't exist
- Contains `entity` and `id` properties
- Example: `{ entity: 'Album', id: 'uuid' }`

### StorageError
- Thrown when database operations fail
- Contains `operation` and `details` properties
