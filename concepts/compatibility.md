---
id: swiftdata.compatibility
type: concept
title: Compatibility
description: Lightweight versus complex schema changes and automatic migration eligibility.
tags: [swiftdata, migrations]
prerequisites:
  - swiftdata.schema_evolution
  - swiftdata.migration_stages
related:
  - swiftdata.migration_strategies
  - swiftdata.stored_properties
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Compatibility** describes whether a schema change can be applied automatically or requires custom migration logic. Adding optional properties with defaults is typically lightweight; renaming or retyping fields is not.

## Mental model

SwiftData evaluates if the old store can adopt the new model shape without data loss. Compatible changes merge quietly at launch. Incompatible changes halt unless a migration stage transforms records.

When in doubt, define an explicit stage—silent failure modes corrupt user trust.

## Example

```swift
// Lightweight: new optional field with default in model
@Model
final class Trip {
    var name: String
    var notes: String = "" // added in V2
}
```

## Common mistakes

- Treating all changes as lightweight and shipping breaking edits.
- Removing properties without migration, leaving orphaned columns or crashes.
- Changing relationship cardinality without a data backfill plan.

## Related concepts

- [Migration Strategies](/concepts/migration_strategies.md)
- [Schema Evolution](/concepts/schema_evolution.md)
- [Migration Stages](/concepts/migration_stages.md)
