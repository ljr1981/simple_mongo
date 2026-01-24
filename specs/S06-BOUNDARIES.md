# S06-BOUNDARIES.md

**Library:** simple_mongo
**Status:** BACKWASH (reverse-engineered from implementation)
**Date:** 2026-01-23
**Note:** Design from research document - boundaries for planned implementation

---

## 1. Input Boundaries

### URI Input

| Boundary | Value | Behavior |
|----------|-------|----------|
| Empty | "" | Precondition violation |
| Invalid scheme | "http://..." | Connection error |
| Invalid host | "mongodb://invalid.host" | has_error = True |
| Invalid port | "mongodb://host:999999" | has_error = True |
| Valid | "mongodb://localhost:27017" | Connects |

### JSON Input

| Boundary | Value | Behavior |
|----------|-------|----------|
| Empty | "" | Treated as {} or error |
| Invalid JSON | "{not valid" | has_error = True |
| Valid empty | "{}" | Valid document |
| Array root | "[...]" | May be error for documents |
| Nested 100 levels | Deep nesting | Valid |
| Nested 101+ levels | Too deep | Server rejects |

### Collection/Database Names

| Boundary | Value | Behavior |
|----------|-------|----------|
| Empty | "" | Error |
| Reserved | "system.indexes" | May fail |
| Very long | 200+ chars | Error |
| Unicode | Valid UTF-8 | Accepted |

## 2. Output Boundaries

### Find Operations

| Condition | Output |
|-----------|--------|
| No matches | Empty list |
| One match | List with 1 item |
| Many matches | List up to limit |
| Server error | has_error = True, empty result |

### Single Document Operations

| Condition | find_one returns |
|-----------|------------------|
| Found | JSON string |
| Not found | Void |
| Error | Void + has_error |

### Count Operations

| Condition | count returns |
|-----------|---------------|
| Empty collection | 0 |
| Matching documents | Positive count |
| Error | 0 + has_error |

### Insert Operations

| Condition | insert returns |
|-----------|----------------|
| Success | ObjectId string |
| Duplicate key | Void + has_error |
| Invalid document | Void + has_error |

## 3. Connection State Boundaries

### State Transitions

```
[Not Connected] --connect()--> [Connected]
[Connected] --disconnect()--> [Not Connected]
[Connected] --error--> [Connected but has_error]
[Not Connected] --operation()--> has_error (precondition)
```

### Connection Errors

| Error | has_error | Recovery |
|-------|-----------|----------|
| Server down | True | Retry connect |
| Auth failed | True | Fix credentials |
| Network timeout | True | Retry |
| Server closed | True | Reconnect |

## 4. Cursor Boundaries

### Iteration State

| State | item | after |
|-------|------|-------|
| Before start | Undefined | False |
| First document | Document | False |
| Last document | Document | False |
| After last | Void | True |
| After close | Void | True |

### Cursor Exhaustion

| Condition | Behavior |
|-----------|----------|
| Empty result set | after = True immediately |
| All consumed | item = Void, after = True |
| Server cursor timeout | has_error = True |

## 5. Query Builder Boundaries

### Chaining

| Operation | Returns |
|-----------|---------|
| All filter methods | Current (fluent) |
| All option methods | Current (fluent) |
| execute | SIMPLE_MONGO_CURSOR |
| execute_one | detachable STRING |
| to_json | STRING |

### Empty Query

| Condition | Equivalent |
|-----------|------------|
| query.execute | find({}) - all documents |
| query.count | Total count |

### Conflicting Options

| Condition | Behavior |
|-----------|----------|
| Multiple sorts | Last wins |
| Multiple limits | Last wins |
| limit(0) | No limit |
| skip negative | Error |

## 6. Update Boundaries

### Update Results

| Condition | Modified Count |
|-----------|----------------|
| No matches | 0 |
| One match | 1 |
| Many matches (update) | N |
| Many matches (update_one) | 1 |
| Invalid update | 0 + has_error |

### Upsert Boundaries

| Condition | Behavior |
|-----------|----------|
| Match found | Updates |
| No match + upsert | Inserts |
| No match - upsert | No change |

## 7. Delete Boundaries

### Delete Results

| Condition | Deleted Count |
|-----------|---------------|
| No matches | 0 |
| One match | 1 |
| Many matches (delete) | N |
| Many matches (delete_one) | 1 |

## 8. Index Boundaries

### Index Creation

| Condition | Result |
|-----------|--------|
| New index | Success |
| Duplicate index | No-op (success) |
| Invalid field | Error |

### Index Limits

| Limit | Value |
|-------|-------|
| Max indexes per collection | 64 |
| Max index key size | 1024 bytes |
| Max compound fields | 32 |

## 9. Aggregation Boundaries

### Pipeline Length

| Limit | Value |
|-------|-------|
| Max stages | 1000 |
| Memory per stage | 100 MB default |

### Result Boundaries

| Condition | Behavior |
|-----------|----------|
| Empty result | Empty cursor |
| Large result | Cursor with batches |
| Pipeline error | has_error = True |

## 10. Transaction Boundaries (Advanced)

### Session State

| State | Operations Allowed |
|-------|-------------------|
| No session | Single-document atomicity |
| In transaction | Multi-document atomicity |
| Aborted | Must start new transaction |
| Committed | Transaction complete |

---

*Generated as backwash specification from existing research document.*
