---
id: swiftdata.migration_strategies
type: concept
title: Migration Strategies
description: Choosing lightweight, staged, or custom migration approaches for schema changes.
tags: [swiftdata, migrations]
prerequisites:
  - swiftdata.migration_stages
  - swiftdata.compatibility
related:
  - swiftdata.schema_evolution
  - swiftdata.model_container
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Migration strategies** balance development speed and data safety: rely on lightweight migration when compatible, chain versioned stages for incremental evolution, and use custom migration code for complex transforms.

## Mental model

Strategy selection starts at the change: *additive* → lightweight; *renames/retypes* → custom stage with fetch-transform-save; *destructive* → export, reset, or explicit user consent. Test upgrades from N-1 and older shipped versions.

Attach strategies to the container via `SchemaMigrationPlan`—not ad hoc at runtime.

## Example

```swift
static let migrateV1toV2 = MigrationStage.custom(
    fromVersion: SchemaV1.self,
    toVersion: SchemaV2.self,
    willMigrate: { context in
        // transform entities
    }
)
```

## Common mistakes

- Resetting user stores in production instead of migrating.
- One giant migration jump without intermediate version snapshots.
- Custom migrations performing partial saves leaving inconsistent graphs.

## Related concepts

- [Schema Evolution](/concepts/schema_evolution.md)
- [Migration Stages](/concepts/migration_stages.md)
- [ModelContainer](/concepts/model_container.md)
