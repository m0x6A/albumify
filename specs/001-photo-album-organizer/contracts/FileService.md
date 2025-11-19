# FileService Contract

**Purpose**: Wrapper for File System Access API and IndexedDB file handle storage

## Interface

### File Selection

```javascript
/**
 * Prompt user to select image files
 * @param {boolean} multiple - Allow multiple file selection
 * @returns {Promise<Array<File>>} Selected files
 * @throws {Error} If user cancels or permission denied
 */
async selectFiles(multiple = true)

/**
 * Prompt user to select a directory
 * @returns {Promise<FileSystemDirectoryHandle>} Directory handle
 * @throws {Error} If user cancels or permission denied
 */
async selectDirectory()

/**
 * Check if File System Access API is supported
 * @returns {boolean} True if supported
 */
isFileSystemAccessSupported()
```

### File Access

```javascript
/**
 * Request persistent permission for a file handle
 * @param {FileSystemFileHandle} handle - File handle to request permission for
 * @returns {Promise<boolean>} True if permission granted
 */
async requestPermission(handle)

/**
 * Store file handle in IndexedDB
 * @param {string} id - Unique identifier for this handle
 * @param {FileSystemFileHandle} handle - File handle to store
 * @returns {Promise<void>}
 * @throws {Error} If storage fails
 */
async storeFileHandle(id, handle)

/**
 * Retrieve file handle from IndexedDB
 * @param {string} id - Handle identifier
 * @returns {Promise<FileSystemFileHandle>} File handle
 * @throws {Error} If handle not found or permission denied
 */
async getFileHandle(id)

/**
 * Read file contents as Blob
 * @param {FileSystemFileHandle} handle - File handle
 * @returns {Promise<Blob>} File contents
 * @throws {Error} If read fails
 */
async readFile(handle)

/**
 * Verify file handle is still valid and accessible
 * @param {FileSystemFileHandle} handle - File handle to verify
 * @returns {Promise<boolean>} True if accessible
 */
async verifyAccess(handle)
```

### Thumbnail Management

```javascript
/**
 * Generate thumbnail from image file
 * @param {File|Blob} imageFile - Source image
 * @param {number} maxSize - Maximum width/height in pixels (default: 300)
 * @returns {Promise<Blob>} JPEG thumbnail
 * @throws {Error} If generation fails
 */
async generateThumbnail(imageFile, maxSize = 300)

/**
 * Store thumbnail in IndexedDB
 * @param {string} id - Unique identifier for thumbnail
 * @param {Blob} thumbnailBlob - Thumbnail image data
 * @returns {Promise<void>}
 * @throws {Error} If storage fails
 */
async storeThumbnail(id, thumbnailBlob)

/**
 * Retrieve thumbnail from IndexedDB
 * @param {string} id - Thumbnail identifier
 * @returns {Promise<Blob|null>} Thumbnail blob or null if not found
 */
async getThumbnail(id)

/**
 * Delete thumbnail from IndexedDB
 * @param {string} id - Thumbnail identifier
 * @returns {Promise<void>}
 */
async deleteThumbnail(id)
```

### Batch Operations

```javascript
/**
 * Process multiple files from directory
 * @param {FileSystemDirectoryHandle} dirHandle - Directory handle
 * @param {Function} filter - Optional filter function for files
 * @returns {AsyncIterator<File>} Iterator of files
 */
async *processDirectory(dirHandle, filter = null)

/**
 * Verify multiple file handles
 * @param {Array<string>} handleIds - Array of handle IDs
 * @returns {Promise<Object>} Map of handleId -> isValid
 */
async verifyMultipleHandles(handleIds)
```

## Usage Example

```javascript
const fileService = new FileService();

// Check support
if (!fileService.isFileSystemAccessSupported()) {
    console.warn('Falling back to file input');
}

// Select files
const files = await fileService.selectFiles(true);

// Store handle and generate thumbnail
for (const file of files) {
    const handleId = uuid();
    
    // Note: File object from file picker already has handle
    await fileService.storeFileHandle(handleId, file.handle);
    
    // Generate and store thumbnail
    const thumbnail = await fileService.generateThumbnail(file, 300);
    await fileService.storeThumbnail(handleId, thumbnail);
}

// Later: retrieve and display
const handle = await fileService.getFileHandle(handleId);
const thumbnail = await fileService.getThumbnail(handleId);

// Create object URL for display
const thumbnailUrl = URL.createObjectURL(thumbnail);
```

## Error Handling

- Permission denied: Re-request permission with user-friendly prompt
- File not found: Handle gracefully, offer to re-select
- Quota exceeded: Warn user, suggest clearing old thumbnails
- Browser incompatibility: Automatic fallback to file input
