---
id: swiftdata.model_container
type: concept
title: ModelContainer
description: Configures schema, storage location, and cloud options for SwiftData.
tags: [swiftdata, container, schema]
prerequisites:
  - swiftdata.model_macro
related:
  - swiftdata.model_context
  - swiftdata.schema_evolution
  - swiftdata.dependency_injection
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

`ModelContainer` is the root object that knows which model types belong to the store and where data lives. You create one (or a few) per app or feature module and derive contexts from it.

## Mental model

Container = schema registry + file URL + migration plan attachment. It is expensive to create; contexts are lighter working sessions. In SwiftUI, attach the container to the scene via `.modelContainer(for:)`.

Multiple containers mean isolated stores—objects do not cross between them.

## Example

```swift
let container = try ModelContainer(
    for: Trip.self, BucketListItem.self,
    migrationPlan: MyMigrationPlan.self
)
```

## Common mistakes

- Creating a new container per view or screen.
- Omitting model types from the container while using them in relationships.
- Ignoring migration plan registration until users have production data.

## Related concepts

- [ModelContext](/concepts/model_context.md)
- [Schema Evolution](/concepts/schema_evolution.md)
- [Dependency Injection](/concepts/dependency_injection.md)
