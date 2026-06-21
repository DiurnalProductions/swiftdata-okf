---
id: swiftdata.migration_stages
type: concept
title: Migration Stages
description: VersionedSchema and SchemaMigrationPlan for multi-step schema upgrades.
tags: [swiftdata, migrations]
prerequisites:
  - swiftdata.schema_evolution
related:
  - swiftdata.compatibility
  - swiftdata.migration_strategies
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Migration stages** chain `VersionedSchema` snapshots with `MigrationStage` definitions in a `SchemaMigrationPlan`. Each stage moves the store from one schema version to the next.

## Mental model

Think of versions as checkpoints: V1 → V2 → V3. Stages can be lightweight (automatic) or custom (data transforms). Register the plan on `ModelContainer` creation so upgrades run before contexts serve data.

Stages are ordered; skipping versions requires a path through intermediate stages.

## Example

```swift
enum AppMigrationPlan: SchemaMigrationPlan {
    static var schemas: [any VersionedSchema.Type] {
        [SchemaV1.self, SchemaV2.self]
    }
    static var stages: [MigrationStage] {
        [migrateV1toV2]
    }
}
```

## Common mistakes

- Omitting schemas from the plan that the container includes.
- Custom migrations that assume data shapes from the wrong version.
- Not running migration tests on real user databases copied from production.

## Related concepts

- [Schema Evolution](/concepts/schema_evolution.md)
- [Compatibility](/concepts/compatibility.md)
- [Migration Strategies](/concepts/migration_strategies.md)
