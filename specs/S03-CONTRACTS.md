# S03-CONTRACTS.md

**Library:** simple_mongo
**Status:** BACKWASH (reverse-engineered from implementation)
**Date:** 2026-01-23
**Note:** Design from research document - contracts not yet implemented

---

## 1. Class Invariants (Planned)

### SIMPLE_MONGO

```eiffel
invariant
    uri_not_empty: not uri.is_empty
    -- Client may be Void before connect
```

### SIMPLE_MONGO_COLLECTION

```eiffel
invariant
    name_not_empty: not name.is_empty
    database_name_not_empty: not database_name.is_empty
    collection_attached: collection /= Void
```

### SIMPLE_MONGO_CURSOR

```eiffel
invariant
    cursor_attached: cursor /= Void
```

## 2. Connection Contracts (Planned)

### SIMPLE_MONGO

| Feature | Precondition | Postcondition |
|---------|--------------|---------------|
| make_with_uri | uri_not_empty: not a_uri.is_empty | uri_set: uri = a_uri |
| connect | not_connected: not is_connected | connected_or_error: is_connected or has_error |
| disconnect | (none) | disconnected: not is_connected |
| ping | is_connected | (returns BOOLEAN) |

## 3. CRUD Operation Contracts (Planned)

### Insert Operations

| Feature | Precondition | Postcondition |
|---------|--------------|---------------|
| insert | is_connected, valid_json: is_valid_json (a_json) | inserted_or_error: has_inserted or has_error |
| insert_many | is_connected, not_empty: not a_json_array.is_empty | (none explicit) |

### Find Operations

| Feature | Precondition | Postcondition |
|---------|--------------|---------------|
| find | is_connected | result_not_void: Result /= Void |
| find_one | is_connected | (detachable STRING) |
| count | is_connected | non_negative: Result >= 0 |

### Update Operations

| Feature | Precondition | Postcondition |
|---------|--------------|---------------|
| update | is_connected | (returns modified count) |
| update_one | is_connected | (returns BOOLEAN) |

### Delete Operations

| Feature | Precondition | Postcondition |
|---------|--------------|---------------|
| delete | is_connected | (returns deleted count) |
| delete_one | is_connected | (returns BOOLEAN) |

## 4. Query Builder Contracts (Planned)

### SIMPLE_MONGO_QUERY

| Feature | Precondition | Postcondition |
|---------|--------------|---------------|
| where | field_not_empty: not a_field.is_empty | Result = Current (fluent) |
| where_in | values_not_empty: not a_values.is_empty | Result = Current |
| limit | positive: a_count > 0 | Result = Current |
| skip | non_negative: a_count >= 0 | Result = Current |
| execute | collection_set: attached collection | Result /= Void |

## 5. Cursor Contracts (Planned)

### SIMPLE_MONGO_CURSOR

| Feature | Precondition | Postcondition |
|---------|--------------|---------------|
| start | (none) | not_before: not before |
| forth | not after | (advances position) |
| item | not after | (detachable STRING) |

## 6. Error Handling Contracts

### Design Philosophy

1. **has_error Pattern:** All operations set has_error and last_error rather than throwing exceptions.

2. **Detachable Results:** Single-item operations (find_one) return detachable STRING.

3. **List Results:** Multi-item operations return lists (possibly empty).

4. **Connection Check:** All database operations require is_connected.

### Error State

```eiffel
-- After any operation:
if mongo.has_error then
    print (mongo.last_error)
end
```

## 7. JSON Validation Contracts (Planned)

### Input Validation

| Input Type | Validation |
|------------|------------|
| JSON document | Must be valid JSON object (starts with {) |
| JSON array | Must be valid JSON array (starts with [) |
| ObjectId | 24-character hex string |

### is_valid_json Query (Planned)

```eiffel
is_valid_json (a_json: STRING): BOOLEAN
    -- Is a_json syntactically valid JSON?
```

## 8. Resource Management Contracts

### Driver Lifecycle

The MONGODB_DRIVER requires explicit initialization and cleanup:

```eiffel
-- Automatically handled by SIMPLE_MONGO:
-- On connect: MONGODB_DRIVER.use (initialization)
-- On disconnect: MONGODB_DRIVER.cleanup
```

### Memory Management

Cursors should be closed when done:
```eiffel
cursor := collection.find_all
-- ... use cursor ...
cursor.close  -- Release resources
```

---

*Generated as backwash specification from existing research document.*
