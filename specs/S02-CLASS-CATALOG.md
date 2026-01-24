# S02-CLASS-CATALOG.md

**Library:** simple_mongo
**Status:** BACKWASH (reverse-engineered from implementation)
**Date:** 2026-01-23
**Note:** Design from research document - implementation incomplete

---

## 1. Class Summary (Planned)

| Class | Type | Role |
|-------|------|------|
| SIMPLE_MONGO | Effective | Main facade - connection and CRUD |
| SIMPLE_MONGO_COLLECTION | Effective | Collection-level operations |
| SIMPLE_MONGO_CURSOR | Effective | Result iteration |
| SIMPLE_MONGO_QUERY | Effective | Fluent query builder |
| SIMPLE_MONGO_JSON | Effective | Document builder helper |

## 2. SIMPLE_MONGO (Main Facade)

**Purpose:** Main entry point for MongoDB operations. Wraps ISE MONGODB_CLIENT with JSON-first API.

**Creation Procedures (Planned):**
- `make` - Connect to localhost:27017
- `make_with_uri (a_uri: STRING)` - Connect with URI string
- `make_for_testing` - Create mock/testable instance

**Feature Groups (Planned):**

| Group | Features | Purpose |
|-------|----------|---------|
| Connection | connect, disconnect, is_connected, ping | Connection management |
| Error Handling | last_error, has_error | Error queries |
| Database Operations | database, database_names, drop_database | Database-level ops |
| Collection Access | collection, use | Get/set default collection |
| Convenience CRUD | insert, insert_many, find, find_one, count, update, update_one, delete, delete_one, find_and_modify | CRUD on default collection |
| Query Building | query | Start query builder |
| Index Management | create_index, drop_index, list_indexes | Index operations |

## 3. SIMPLE_MONGO_COLLECTION

**Purpose:** Collection-level CRUD operations with JSON interface.

**Feature Groups (Planned):**

| Group | Features | Purpose |
|-------|----------|---------|
| CRUD | insert_one, insert_many, find, find_all, find_one, count, update_one, update_many, delete_one, delete_many | Data operations |
| Advanced | aggregate, drop | Aggregation and management |
| Status | has_error, last_error, name, database_name | State queries |

## 4. SIMPLE_MONGO_CURSOR

**Purpose:** Lazy iteration over query results.

**Feature Groups (Planned):**

| Group | Features | Purpose |
|-------|----------|---------|
| Iteration | start, item, forth, after | Standard iteration |
| Conversion | to_list | Materialize all results |
| Status | has_error, error_message | Error handling |

## 5. SIMPLE_MONGO_QUERY

**Purpose:** Fluent query builder for MongoDB queries.

**Feature Groups (Planned):**

| Group | Features | Purpose |
|-------|----------|---------|
| Filters | where, where_eq, where_ne, where_gt, where_gte, where_lt, where_lte, where_in, where_regex, where_exists | Comparison operators |
| Logical | and_, or_, not_ | Boolean operators |
| Options | sort, limit, skip, project | Query modifiers |
| Execution | to_json, execute, execute_one, count | Run the query |

## 6. SIMPLE_MONGO_JSON

**Purpose:** Helper class for building BSON/JSON documents.

**Feature Groups (Planned):**

| Group | Features | Purpose |
|-------|----------|---------|
| Document Building | put_string, put_integer, put_double, put_boolean, put_null, put_array, put_object, put_date, put_object_id, to_json | Build documents |

## 7. ISE Library Classes Used

| Class | Source | Purpose |
|-------|--------|---------|
| MONGODB_DRIVER | ISE mongodb | Driver initialization |
| MONGODB_CLIENT | ISE mongodb | Server connection |
| MONGODB_COLLECTION | ISE mongodb | CRUD operations |
| MONGODB_CURSOR | ISE mongodb | Result iteration |
| MONGODB_DATABASE | ISE mongodb | Database operations |
| MONGODB_URI | ISE mongodb | URI parsing |
| BSON | ISE bson | Document representation |
| BSON_OID | ISE bson | ObjectID generation |
| BSON_ERROR | ISE bson | Error handling |

## 8. Class Relationships (Planned)

```
SIMPLE_MONGO (facade)
    |
    +-- owns --> MONGODB_CLIENT (ISE)
    +-- creates --> SIMPLE_MONGO_COLLECTION
    +-- creates --> SIMPLE_MONGO_QUERY
    |
SIMPLE_MONGO_COLLECTION
    |
    +-- owns --> MONGODB_COLLECTION (ISE)
    +-- creates --> SIMPLE_MONGO_CURSOR
    |
SIMPLE_MONGO_CURSOR
    |
    +-- owns --> MONGODB_CURSOR (ISE)
    |
SIMPLE_MONGO_QUERY
    |
    +-- uses --> BSON (ISE)
    +-- executes via --> SIMPLE_MONGO_COLLECTION
```

---

*Generated as backwash specification from existing research document.*
