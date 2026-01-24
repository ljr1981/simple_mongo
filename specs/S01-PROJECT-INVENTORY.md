# S01-PROJECT-INVENTORY.md

**Library:** simple_mongo
**Status:** BACKWASH (reverse-engineered from implementation)
**Date:** 2026-01-23
**Note:** This library is in early development - design specs from research, implementation incomplete

---

## 1. Project Overview

| Field | Value |
|-------|-------|
| Name | simple_mongo |
| Purpose | MongoDB wrapper with JSON-first API |
| Phase | Early Development (Research Complete) |
| Primary Facade | SIMPLE_MONGO (planned) |
| ECF | (not yet created) |
| Wraps | ISE MongoDB library |

## 2. File Inventory

### Current Files

| File | Purpose |
|------|---------|
| build.sh | Build script (placeholder) |
| CHANGELOG.md | Version history |
| README.md | Library overview (minimal) |
| testing/lib_tests.e | Placeholder test class |

### Planned Source Files (from research)

| File | Class | Purpose |
|------|-------|---------|
| src/simple_mongo.e | SIMPLE_MONGO | Main facade with connection and CRUD |
| src/simple_mongo_collection.e | SIMPLE_MONGO_COLLECTION | Collection operations |
| src/simple_mongo_cursor.e | SIMPLE_MONGO_CURSOR | Result iteration |
| src/simple_mongo_query.e | SIMPLE_MONGO_QUERY | Query builder |
| src/simple_mongo_json.e | SIMPLE_MONGO_JSON | Document builder |

### Documentation Files

| File | Purpose |
|------|---------|
| research/SIMPLE_MONGO_RESEARCH.md | 7-step research document (complete) |
| docs/ | Documentation directory |

## 3. Dependencies

### ISE Libraries

| Library | ECF Path | Purpose |
|---------|----------|---------|
| mongodb | $ISE_LIBRARY/contrib/library/persistency/mongo/mongodb/mongodb.ecf | MongoDB driver |
| bson | $ISE_LIBRARY/contrib/library/persistency/mongo/bson/lib/bson.ecf | BSON encoding |
| base | $ISE_LIBRARY/library/base/base.ecf | Base classes |
| time | $ISE_LIBRARY/library/time/time.ecf | Date/time classes |

### External Dependencies

| Dependency | Location | Purpose |
|------------|----------|---------|
| libmongoc | $ISE_LIBRARY/contrib/library/persistency/mongo/C/driver | MongoDB C driver |
| MongoDB Server | External | Required for operations |

## 4. Build Targets (Planned)

| Target | Type | Purpose |
|--------|------|---------|
| simple_mongo | library | Main library build |
| simple_mongo_tests | executable | Test runner |

## 5. Server Requirements

**CRITICAL:** Unlike other simple_* wrappers, simple_mongo requires a running MongoDB server for most operations.

| Requirement | Value |
|-------------|-------|
| MongoDB Server | 4.0+ recommended |
| Default port | 27017 |
| Default host | localhost |
| Default URI | mongodb://localhost:27017 |

---

*Generated as backwash specification from existing research document.*
