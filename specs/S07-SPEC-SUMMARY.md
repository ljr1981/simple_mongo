# S07-SPEC-SUMMARY.md

**Library:** simple_mongo
**Status:** BACKWASH (reverse-engineered from implementation)
**Date:** 2026-01-23
**Note:** Design from research document - implementation incomplete

---

## 1. Library Purpose

simple_mongo provides a simplified wrapper around ISE's MongoDB library with a JSON-first API. Key features:

- JSON strings for input/output (not raw BSON)
- Fluent query builder
- Automatic driver lifecycle management
- Simplified error handling (has_error pattern)
- Connection pooling abstraction

**CRITICAL:** Unlike other simple_* wrappers, simple_mongo requires a running MongoDB server for most operations.

## 2. API Summary (Planned)

### Five Classes

| Class | Purpose |
|-------|---------|
| SIMPLE_MONGO | Main facade - connection and CRUD |
| SIMPLE_MONGO_COLLECTION | Collection-level operations |
| SIMPLE_MONGO_CURSOR | Result iteration |
| SIMPLE_MONGO_QUERY | Fluent query builder |
| SIMPLE_MONGO_JSON | Document builder helper |

### Core Operations

| Category | Key Features |
|----------|--------------|
| Connection | make, connect, disconnect, ping |
| CRUD | insert, find, update, delete |
| Query Building | where_*, sort, limit, skip |
| Aggregation | aggregate |
| Indexes | create_index, drop_index |

## 3. Design Decisions

| Decision | Rationale |
|----------|-----------|
| JSON-first | Hide BSON complexity from users |
| Fluent queries | Natural query construction |
| has_error pattern | Consistent error handling |
| Auto driver init | Users don't manage C driver lifecycle |
| Testable design | make_for_testing for unit tests |

## 4. Usage Patterns (Planned)

### Basic CRUD

```eiffel
mongo: SIMPLE_MONGO
create mongo.make_with_uri ("mongodb://localhost:27017")
mongo.use ("mydb", "users")

-- Insert
id := mongo.insert ("{%"name%": %"Alice%", %"age%": 30}")

-- Find
results := mongo.find ("{%"age%": {%"$gt%": 25}}")
across results as doc loop
    print (doc.item)
end

-- Update
mongo.update ("{%"name%": %"Alice%"}", "{%"$set%": {%"age%": 31}}")

-- Delete
mongo.delete_one ("{%"name%": %"Alice%"}")

mongo.disconnect
```

### Query Builder

```eiffel
cursor := mongo.query
    .where_gt ("age", 25)
    .where_eq ("status", "active")
    .sort ("name", True)
    .limit (10)
    .execute

across cursor as doc loop
    print (doc.item)
end
```

### Error Handling

```eiffel
mongo.insert (invalid_json)
if mongo.has_error then
    print ("Error: " + mongo.last_error)
end
```

## 5. Testing Strategy

### Unit Tests (No Server)

| Test | What's Tested |
|------|---------------|
| JSON validation | Input/output conversion |
| Query building | Query string construction |
| Document building | SIMPLE_MONGO_JSON |
| URI parsing | Connection string handling |

### Integration Tests (Server Required)

| Test | What's Tested |
|------|---------------|
| Connection | Connect/disconnect/ping |
| CRUD | Insert/find/update/delete |
| Queries | Complex query execution |
| Aggregation | Pipeline execution |
| Indexes | Create/drop/list |

## 6. Dependencies

| Dependency | Purpose |
|------------|---------|
| ISE mongodb.ecf | MongoDB driver wrapper |
| ISE bson.ecf | BSON encoding |
| libmongoc (C) | Underlying C driver |
| MongoDB Server | External requirement |

## 7. Implementation Status

| Component | Status |
|-----------|--------|
| Research document | COMPLETE |
| specs/ documents | COMPLETE |
| ECF configuration | NOT STARTED |
| SIMPLE_MONGO | NOT STARTED |
| SIMPLE_MONGO_COLLECTION | NOT STARTED |
| SIMPLE_MONGO_CURSOR | NOT STARTED |
| SIMPLE_MONGO_QUERY | NOT STARTED |
| SIMPLE_MONGO_JSON | NOT STARTED |
| Unit tests | PLACEHOLDER |
| Integration tests | NOT STARTED |

## 8. Limitations (Planned)

| Limitation | Workaround |
|------------|------------|
| Server required | Use mocking for unit tests |
| Not thread-safe | One cursor per thread |
| JSON overhead | Use raw BSON for performance |
| Windows only (initially) | Extend for Linux/macOS |

## 9. Future Enhancements

| Enhancement | Priority |
|-------------|----------|
| GridFS support | Medium |
| Change streams | Low |
| Transactions | Medium |
| Linux/macOS support | High |
| Connection pooling config | Low |

---

*Generated as backwash specification from existing research document.*
