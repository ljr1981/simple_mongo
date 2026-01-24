# S04-FEATURE-SPECS.md

**Library:** simple_mongo
**Status:** BACKWASH (reverse-engineered from implementation)
**Date:** 2026-01-23
**Note:** Design from research document - features not yet implemented

---

## 1. SIMPLE_MONGO Features (Planned)

### Creation

```eiffel
make
    -- Connect to localhost:27017 with default database.

make_with_uri (a_uri: STRING)
    -- Connect using MongoDB URI string.
    -- Examples:
    --   "mongodb://localhost:27017"
    --   "mongodb://user:password@host:27017/database"
    require
        uri_not_empty: not a_uri.is_empty

make_for_testing
    -- Create mock instance for unit testing (no server required).
```

### Connection Management

```eiffel
connect: BOOLEAN
    -- Establish connection to MongoDB server.
    -- Returns True if successful.

disconnect
    -- Close connection and release resources.

is_connected: BOOLEAN
    -- Is currently connected to server?

ping: BOOLEAN
    -- Test server connectivity.
    -- Returns True if server responds.
```

### Error Handling

```eiffel
has_error: BOOLEAN
    -- Did last operation fail?

last_error: STRING
    -- Error message from last failed operation.
```

### Database Operations

```eiffel
database (a_name: STRING): SIMPLE_MONGO_DATABASE
    -- Get database handle.

database_names: LIST [STRING]
    -- List all database names.

drop_database (a_name: STRING): BOOLEAN
    -- Delete database and all its collections.
```

### Collection Access

```eiffel
collection (a_db, a_name: STRING): SIMPLE_MONGO_COLLECTION
    -- Get collection handle.

use (a_db, a_collection: STRING)
    -- Set default database and collection for convenience methods.
```

### Convenience CRUD

All convenience methods operate on the default collection set via `use`.

```eiffel
insert (a_json: STRING): STRING
    -- Insert document, return inserted _id.
    -- Example: id := mongo.insert ("{%"name%": %"Alice%", %"age%": 30}")

insert_many (a_json_array: STRING): LIST [STRING]
    -- Insert multiple documents, return list of _ids.

find (a_query_json: STRING): LIST [STRING]
    -- Find documents matching query.
    -- Example: results := mongo.find ("{%"age%": {%"$gt%": 25}}")

find_one (a_query_json: STRING): detachable STRING
    -- Find first matching document.

count (a_query_json: STRING): INTEGER_64
    -- Count documents matching query.

update (a_query_json, a_update_json: STRING): INTEGER
    -- Update matching documents, return count.

update_one (a_query_json, a_update_json: STRING): BOOLEAN
    -- Update first matching document.

delete (a_query_json: STRING): INTEGER
    -- Delete matching documents, return count.

delete_one (a_query_json: STRING): BOOLEAN
    -- Delete first matching document.

find_and_modify (a_query_json, a_update_json: STRING): detachable STRING
    -- Atomically find and modify document.
```

### Query Builder

```eiffel
query: SIMPLE_MONGO_QUERY
    -- Start building a query.
    -- Example:
    --   results := mongo.query
    --       .where_gt ("age", 25)
    --       .sort ("name", True)
    --       .limit (10)
    --       .execute
```

### Index Management

```eiffel
create_index (a_field: STRING; a_ascending: BOOLEAN): BOOLEAN
    -- Create index on field.

drop_index (a_name: STRING): BOOLEAN
    -- Drop index by name.

list_indexes: LIST [STRING]
    -- List all indexes on default collection.
```

## 2. SIMPLE_MONGO_COLLECTION Features (Planned)

### CRUD Operations

```eiffel
insert_one (a_json: STRING): detachable STRING
    -- Insert document, return _id or Void on error.

insert_many (a_json_array: STRING): LIST [STRING]
    -- Insert multiple documents.

find (a_query, a_opts: STRING): SIMPLE_MONGO_CURSOR
    -- Query with options.

find_all: SIMPLE_MONGO_CURSOR
    -- Get all documents.

find_one (a_query: STRING): detachable STRING
    -- Get first matching document.

count (a_query: STRING): INTEGER_64
    -- Count matching documents.

update_one (a_query, a_update: STRING): BOOLEAN
    -- Update first match.

update_many (a_query, a_update: STRING): INTEGER
    -- Update all matches, return count.

delete_one (a_query: STRING): BOOLEAN
    -- Delete first match.

delete_many (a_query: STRING): INTEGER
    -- Delete all matches, return count.

aggregate (a_pipeline_json: STRING): SIMPLE_MONGO_CURSOR
    -- Run aggregation pipeline.

drop: BOOLEAN
    -- Delete the collection.
```

### Status

```eiffel
has_error: BOOLEAN
last_error: STRING
name: STRING
database_name: STRING
```

## 3. SIMPLE_MONGO_CURSOR Features (Planned)

### Iteration

```eiffel
start
    -- Begin iteration.

item: detachable STRING
    -- Current document as JSON.

forth
    -- Move to next document.

after: BOOLEAN
    -- End of results?

to_list: LIST [STRING]
    -- Convert all remaining results to list.
```

### Status

```eiffel
has_error: BOOLEAN
error_message: STRING
```

## 4. SIMPLE_MONGO_QUERY Features (Planned)

### Comparison Filters

```eiffel
where (a_field: STRING; a_value: ANY): like Current
    -- Equal to (shorthand).

where_eq (a_field: STRING; a_value: ANY): like Current
    -- Equal to.

where_ne (a_field: STRING; a_value: ANY): like Current
    -- Not equal to.

where_gt (a_field: STRING; a_value: ANY): like Current
    -- Greater than.

where_gte (a_field: STRING; a_value: ANY): like Current
    -- Greater than or equal.

where_lt (a_field: STRING; a_value: ANY): like Current
    -- Less than.

where_lte (a_field: STRING; a_value: ANY): like Current
    -- Less than or equal.

where_in (a_field: STRING; a_values: ARRAY [ANY]): like Current
    -- In array.

where_regex (a_field, a_pattern: STRING): like Current
    -- Matches regex.

where_exists (a_field: STRING; a_exists: BOOLEAN): like Current
    -- Field exists (or not).
```

### Logical Operators

```eiffel
and_ (a_query: SIMPLE_MONGO_QUERY): like Current
    -- Logical AND.

or_ (a_query: SIMPLE_MONGO_QUERY): like Current
    -- Logical OR.

not_ (a_query: SIMPLE_MONGO_QUERY): like Current
    -- Logical NOT.
```

### Query Options

```eiffel
sort (a_field: STRING; a_ascending: BOOLEAN): like Current
    -- Sort by field.

limit (a_count: INTEGER): like Current
    -- Limit results.

skip (a_count: INTEGER): like Current
    -- Skip first N results.

project (a_fields: ARRAY [STRING]): like Current
    -- Include only specified fields.
```

### Execution

```eiffel
to_json: STRING
    -- Get query as JSON string.

execute: SIMPLE_MONGO_CURSOR
    -- Run query, return cursor.

execute_one: detachable STRING
    -- Run query, return first result.

count: INTEGER_64
    -- Run count query.
```

## 5. SIMPLE_MONGO_JSON Features (Planned)

### Document Building

```eiffel
make
    -- Create empty document.

put_string (a_key, a_value: STRING)
put_integer (a_key: STRING; a_value: INTEGER_64)
put_double (a_key: STRING; a_value: REAL_64)
put_boolean (a_key: STRING; a_value: BOOLEAN)
put_null (a_key: STRING)
put_array (a_key: STRING; a_values: ARRAY [ANY])
put_object (a_key: STRING; a_value: SIMPLE_MONGO_JSON)
put_date (a_key: STRING; a_date: DATE_TIME)
put_object_id (a_key: STRING)
    -- Auto-generate ObjectId.

to_json: STRING
    -- Convert to JSON string.
```

---

*Generated as backwash specification from existing research document.*
