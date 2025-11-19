# PhotoService Contract

**Purpose**: Business logic for photo management operations

## Interface

### Photo Operations

```javascript
/**
 * Add photos to an album
 * @param {string} albumId - Album UUID
 * @param {Array<File>} files - Array of image files
 * @returns {Promise<Array<Photo>>} Created photo objects
 * @throws {ValidationError} If files invalid (size, type)
 * @throws {StorageQuotaError} If exceeds 10GB limit
 * @throws {NotFoundError} If album doesn't exist
 */
async addPhotos(albumId, files)

/**
 * Add photos from directory
 * @param {string} albumId - Album UUID
 * @param {FileSystemDirectoryHandle} dirHandle - Directory handle
 * @returns {Promise<Array<Photo>>} Created photo objects
 * @throws {ValidationError} If files invalid
 * @throws {StorageQuotaError} If exceeds 10GB limit
 */
async addPhotosFromDirectory(albumId, dirHandle)

/**
 * Get photo by ID
 * @param {string} photoId - Photo UUID
 * @returns {Promise<Photo>} Photo object
 * @throws {NotFoundError} If photo doesn't exist
 */
async getPhoto(photoId)

/**
 * Get all photos in an album
 * @param {string} albumId - Album UUID
 * @param {Object} options - Query options
 * @param {string} [options.sortBy] - 'added_at' | 'display_order'
 * @param {string} [options.order] - 'asc' | 'desc'
 * @returns {Promise<Array<Photo>>} Array of photos
 */
async getPhotosInAlbum(albumId, options = {})

/**
 * Remove photo from album
 * @param {string} photoId - Photo UUID
 * @returns {Promise<void>}
 * @throws {NotFoundError} If photo doesn't exist
 */
async removePhoto(photoId)

/**
 * Remove multiple photos
 * @param {Array<string>} photoIds - Array of photo UUIDs
 * @returns {Promise<void>}
 */
async removePhotos(photoIds)
```

### Photo Display

```javascript
/**
 * Get photo thumbnail Blob
 * @param {string} photoId - Photo UUID
 * @returns {Promise<Blob>} Thumbnail blob
 * @throws {NotFoundError} If photo or thumbnail doesn't exist
 */
async getPhotoThumbnail(photoId)

/**
 * Get full-size photo Blob
 * @param {string} photoId - Photo UUID
 * @returns {Promise<Blob>} Full image blob
 * @throws {NotFoundError} If photo doesn't exist
 * @throws {PermissionError} If file handle permission denied
 */
async getFullPhoto(photoId)

/**
 * Get photo display URL (object URL from thumbnail)
 * @param {string} photoId - Photo UUID
 * @returns {Promise<string>} Object URL (must be revoked after use)
 */
async getPhotoDisplayUrl(photoId)

/**
 * Regenerate thumbnail for photo
 * @param {string} photoId - Photo UUID
 * @returns {Promise<void>}
 * @throws {NotFoundError} If photo doesn't exist
 */
async regenerateThumbnail(photoId)
```

### Photo Organization

```javascript
/**
 * Update photo display order within album
 * @param {string} albumId - Album UUID
 * @param {Array<{id: string, order: number}>} orderUpdates - New orders
 * @returns {Promise<void>}
 */
async updatePhotoOrder(albumId, orderUpdates)

/**
 * Move photo to different album
 * @param {string} photoId - Photo UUID
 * @param {string} targetAlbumId - Target album UUID
 * @returns {Promise<void>}
 * @throws {NotFoundError} If photo or album doesn't exist
 */
async movePhoto(photoId, targetAlbumId)

/**
 * Move multiple photos to different album
 * @param {Array<string>} photoIds - Photo UUIDs
 * @param {string} targetAlbumId - Target album UUID
 * @returns {Promise<void>}
 */
async movePhotos(photoIds, targetAlbumId)
```

### Validation & Storage

```javascript
/**
 * Validate photo files before adding
 * @param {Array<File>} files - Files to validate
 * @returns {Object} Validation results
 * @property {Array<File>} valid - Valid files
 * @property {Array<{file: File, errors: Array<string>}>} invalid - Invalid files with errors
 */
validatePhotoFiles(files)

/**
 * Check storage quota before adding photos
 * @param {number} additionalBytes - Bytes to add
 * @returns {Promise<Object>} Quota info
 * @property {boolean} allowed - True if addition allowed
 * @property {number} currentBytes - Current usage
 * @property {number} remainingBytes - Remaining space
 * @property {boolean} warning - True if over 80% used
 * @throws {StorageQuotaError} If would exceed 10GB limit
 */
async checkStorageQuota(additionalBytes)

/**
 * Get current storage usage
 * @returns {Promise<Object>} Storage info
 * @property {number} totalBytes - Total bytes used
 * @property {number} photoCount - Total photos
 * @property {number} percentUsed - Percentage of 10GB used
 */
async getStorageUsage()
```

## Data Types

### Photo

```typescript
interface Photo {
    id: string;                // UUID
    albumId: string;           // Album UUID
    filename: string;          // Original filename
    fileHandleId: string;      // IndexedDB key for file handle
    fileSize: number;          // Bytes (max 50MB)
    mimeType: string;          // image/jpeg|png|gif|webp
    width?: number;            // Pixels
    height?: number;           // Pixels
    thumbnailBlobId?: string;  // IndexedDB key for thumbnail
    addedAt: string;           // ISO 8601 timestamp
    displayOrder: number;      // Order in album
}
```

## Usage Example

```javascript
const photoService = new PhotoService(databaseService, fileService);

// Validate files first
const files = await fileService.selectFiles(true);
const validation = photoService.validatePhotoFiles(files);

if (validation.invalid.length > 0) {
    console.error('Invalid files:', validation.invalid);
}

// Check quota
const quota = await photoService.checkStorageQuota(
    validation.valid.reduce((sum, f) => sum + f.size, 0)
);

if (quota.warning) {
    console.warn(`Storage ${quota.percentUsed}% used`);
}

// Add photos
try {
    const photos = await photoService.addPhotos(albumId, validation.valid);
    console.log(`Added ${photos.length} photos`);
} catch (error) {
    if (error instanceof StorageQuotaError) {
        alert('Storage limit exceeded');
    }
}

// Get photos for display
const albumPhotos = await photoService.getPhotosInAlbum(albumId);
for (const photo of albumPhotos) {
    const url = await photoService.getPhotoDisplayUrl(photo.id);
    // Display image with url
    // Remember to revoke: URL.revokeObjectURL(url)
}

// Remove photo
await photoService.removePhoto(photoId);
```

## Error Handling

### ValidationError
- Invalid file type or size
- Contains `file`, `field`, and `message`

### StorageQuotaError
- Would exceed 10GB limit
- Contains `requested`, `current`, and `limit`

### PermissionError
- File handle permission denied
- User needs to re-grant access
- Contains `handleId` and suggestion to re-select

### NotFoundError
- Photo or album doesn't exist
- Contains `entity` and `id`
