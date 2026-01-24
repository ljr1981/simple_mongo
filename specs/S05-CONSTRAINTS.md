# S05-CONSTRAINTS.md

**Library:** simple_mongo
**Status:** BACKWASH (reverse-engineered from implementation)
**Date:** 2026-01-23
**Note:** Design from research document - constraints for planned implementation

---

## 1. Server Requirements

### MongoDB Server

| Requirement | Value | Notes |
|-------------|-------|-------|
| Version | 4.0+ | Recommended for full features |
| Minimum | 3.6 | Basic operations |
| Default port | 27017 | Standard MongoDB port |
| Default host | localhost | Local development |

### Server Must Be Running

Unlike other simple_* libraries, simple_mongo requires an external server:
- Unit tests can use mocking
- Integration tests require actual server
- Production use requires server availability

## 2. Connection String Format

### MongoDB URI

```
mongodb://[username:password@]host1[:port1][,...hostN[:portN]][/[database][?options]]
```

### Valid Examples

| URI | Description |
|-----|-------------|
| mongodb://localhost:27017 | Local, no auth |
| mongodb://localhost | Local, default port |
| mongodb://user:pass@host:27017/db | With authentication |
| mongodb://host1,host2,host3/db?replicaSet=rs | Replica set |
| mongodb://host:27017/db?authSource=admin | Auth against admin |

### Invalid URIs

| URI | Problem |
|-----|---------|
| (empty) | Precondition violation |
| localhost:27017 | Missing mongodb:// prefix |
| mongodb:// | Missing host |

## 3. JSON Format Constraints

### Document Requirements

| Constraint | Valid | Invalid |
|------------|-------|---------|
| Format | JSON object {} | Bare values, arrays as root |
| Encoding | UTF-8 | Other encodings |
| Keys | Strings | Numeric keys |
| Values | JSON types | Binary (use BSON directly) |

### Special MongoDB Types in JSON

| Type | JSON Representation |
|------|---------------------|
| ObjectId | {"$oid": "507f1f77bcf86cd799439011"} |
| Date | {"$date": "2024-01-01T00:00:00Z"} |
| Binary | {"$binary": {"base64": "...", "subType": "00"}} |
| Regex | {"$regex": "pattern", "$options": "i"} |

## 4. Query Operator Constraints

### Comparison Operators

| Operator | JSON | Example |
|----------|------|---------|
| Equal | (implicit) | {"age": 30} |
| Not equal | $ne | {"age": {"$ne": 30}} |
| Greater than | $gt | {"age": {"$gt": 25}} |
| Greater or equal | $gte | {"age": {"$gte": 25}} |
| Less than | $lt | {"age": {"$lt": 30}} |
| Less or equal | $lte | {"age": {"$lte": 30}} |
| In array | $in | {"status": {"$in": ["A", "B"]}} |
| Regex | $regex | {"name": {"$regex": "^A"}} |
| Exists | $exists | {"email": {"$exists": true}} |

### Logical Operators

| Operator | JSON | Example |
|----------|------|---------|
| AND | $and | {"$and": [{...}, {...}]} |
| OR | $or | {"$or": [{...}, {...}]} |
| NOT | $not | {"age": {"$not": {"$gt": 25}}} |

## 5. Update Operator Constraints

### Field Update Operators

| Operator | JSON | Example |
|----------|------|---------|
| Set | $set | {"$set": {"name": "Alice"}} |
| Unset | $unset | {"$unset": {"temp": ""}} |
| Increment | $inc | {"$inc": {"count": 1}} |
| Multiply | $mul | {"$mul": {"price": 1.1}} |
| Rename | $rename | {"$rename": {"old": "new"}} |

### Array Update Operators

| Operator | JSON | Purpose |
|----------|------|---------|
| $push | {"$push": {"arr": val}} | Add to array |
| $pull | {"$pull": {"arr": val}} | Remove from array |
| $addToSet | {"$addToSet": {"arr": val}} | Add unique |

## 6. Collection Name Constraints

### Valid Names

| Constraint | Rule |
|------------|------|
| Length | 1-120 bytes (UTF-8) |
| Characters | Most Unicode allowed |
| Start | Cannot start with "system." |
| Content | Cannot contain $ or null |

### Invalid Names

| Name | Reason |
|------|--------|
| (empty) | Too short |
| system.users | Reserved prefix |
| my$collection | Contains $ |

## 7. Field Name Constraints

### Valid Field Names

| Constraint | Rule |
|------------|------|
| Top-level | Cannot start with $ |
| Content | Cannot contain . or null |
| _id | Reserved for document ID |

## 8. Size Constraints

### Document Size

| Constraint | Value |
|------------|-------|
| Maximum document | 16 MB |
| Maximum nesting | 100 levels |

### Batch Size

| Operation | Limit |
|-----------|-------|
| Insert batch | 100,000 documents |
| Cursor batch | 16 MB per batch |

## 9. Thread Safety

### Not Thread-Safe

- MONGODB_CURSOR is NOT thread-safe
- Each thread should have its own cursor
- Connection pooling handled by C driver

### SCOOP Consideration

```eiffel
-- For SCOOP, wrap mongo client as separate:
separate mongo: SIMPLE_MONGO
```

## 10. Platform Constraints

### Windows

| Dependency | Location |
|------------|----------|
| mongoc-1.0.lib | ISE contrib/mongo/C/driver/lib |
| bson-1.0.lib | ISE contrib/mongo/C/driver/lib |

### Library Initialization

```eiffel
-- Must call before any operations:
{MONGODB_DRIVER}.use

-- Must call on shutdown:
{MONGODB_DRIVER}.cleanup
```

The SIMPLE_MONGO wrapper handles this automatically.

---

*Generated as backwash specification from existing research document.*
