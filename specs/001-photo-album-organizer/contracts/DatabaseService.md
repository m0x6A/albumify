# DatabaseService Contract

**Purpose**: Wrapper for sql.js database operations with persistence to IndexedDB

## Interface

### Initialization

```javascript
/**
 * Initialize SQLite database and load from IndexedDB if exists
 * @returns {Promise<void>}
 * @throws {Error} If database initialization fails
 */
async init()

/**
 * Execute schema migrations if needed
 * @returns {Promise<void>}
 * @throws {Error} If migration fails
 */
async migrate()
```

### Query Operations

```javascript
/**
 * Execute a SELECT query
 * @param {string} sql - SQL query with ? placeholders
 * @param {Array} params - Parameter values
 * @returns {Promise<Array<Object>>} Query results as array of objects
 * @throws {Error} If query fails
 */
async query(sql, params = [])

/**
 * Execute an INSERT/UPDATE/DELETE query
 * @param {string} sql - SQL statement with ? placeholders
 * @param {Array} params - Parameter values
 * @returns {Promise<{changes: number, lastInsertId: string}>} Affected rows and last insert ID
 * @throws {Error} If execution fails
 */
async execute(sql, params = [])

/**
 * Execute multiple statements in a transaction
 * @param {Array<{sql: string, params: Array}>} statements - Array of SQL statements
 * @returns {Promise<void>}
 * @throws {Error} If transaction fails (rollback automatic)
 */
async transaction(statements)
```

### Persistence

```javascript
/**
 * Save database to IndexedDB
 * @returns {Promise<void>}
 * @throws {Error} If save fails
 */
async persist()

/**
 * Export database as Uint8Array
 * @returns {Promise<Uint8Array>} Database binary data
 */
async export()

/**
 * Close database connection and save
 * @returns {Promise<void>}
 */
async close()
```

## Usage Example

```javascript
const db = new DatabaseService();
await db.init();

// Query
const albums = await db.query(
    'SELECT * FROM albums WHERE date >= ? ORDER BY date DESC',
    ['2025-01-01']
);

// Execute
const result = await db.execute(
    'INSERT INTO albums (id, title, date, created_at, updated_at) VALUES (?, ?, ?, ?, ?)',
    [uuid(), 'Vacation', '2025-06-15', now(), now()]
);

// Transaction
await db.transaction([
    {
        sql: 'INSERT INTO photos (...) VALUES (...)',
        params: [...]
    },
    {
        sql: 'UPDATE storage_quota SET total_bytes = total_bytes + ?, photo_count = photo_count + 1',
        params: [fileSize]
    }
]);

await db.persist();
```

## Error Handling

- All methods throw errors with descriptive messages
- Transaction failures trigger automatic rollback
- Database corruption triggers re-initialization warning
- IndexedDB failures logged but don't crash app (in-memory fallback)
