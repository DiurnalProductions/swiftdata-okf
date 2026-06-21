---
id: swiftdata.schema_evolution
type: concept
title: Schema Evolution
description: How @Model definitions map to versioned schemas that change over time.
tags: [swiftdata, migrations, schema]
prerequisites:
  - swiftdata.model_macro
  - swiftdata.stored_properties
related:
  - swiftdata.migration_stages
  - swiftdata.compatibility
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Schema evolution** is the process of changing model definitions—adding properties, renaming fields, altering relationships—while preserving or transforming existing user data. SwiftData derives schemas from `@Model` types and versions them for migration.

## Mental model

Your Swift model types are the source of truth for the *desired* schema; on disk lies the *actual* schema from prior app versions. Launch compares them and runs migration plans when they diverge. Lightweight changes may auto-migrate; complex changes need explicit stages.

Plan schema changes before shipping—migrations are inevitable in real applications.

## Example

```swift
enum SchemaV1: VersionedSchema {
    static var models: [any PersistentModel.Type] { [Trip.self] }
}

enum SchemaV2: VersionedSchema {
    static var models: [any PersistentModel.Type] { [Trip.self, Note.self] }
}
```

## Common mistakes

- Renaming properties without a migration mapping, losing data.
- Changing property types incompatibly without transformation.
- Shipping schema breaks without testing upgrades from prior versions.

## Related concepts

- [Migration Stages](/concepts/migration_stages.md)
- [Compatibility](/concepts/compatibility.md)
- [Stored Properties](/concepts/stored_properties.md)
