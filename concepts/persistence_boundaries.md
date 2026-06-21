---
id: swiftdata.persistence_boundaries
type: concept
title: Persistence Boundaries
description: Deciding what belongs in SwiftData versus network, files, or ephemeral state.
tags: [swiftdata, architecture, boundaries]
prerequisites:
  - swiftdata.model_context
  - swiftdata.separation_of_concerns
related:
  - swiftdata.swiftdata_vs_core_data
  - swiftdata.object_graph_vs_relational
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Persistence boundaries** define which state is local object graph data, which is remote server truth, and which is transient UI. SwiftData excels at on-device structured graphs—not every byte your app touches.

## Mental model

Put durable, queryable, relational *local* domain state in SwiftData: user-created content, offline caches modeled as objects, settings with relationships. Keep ephemeral UI in `@State`, server APIs in network layers, large assets in the file system or CDN. Synced apps need a strategy for server authority vs local graph merges—often outside raw SwiftData APIs.

Boundaries prevent bloated schemas and impossible migrations.

## Example

```swift
@Model
final class CachedArticle {
    var remoteID: String
    var title: String
    var lastFetched: Date
    // Image bytes live on disk, not in the graph
    var imagePath: String?
}
```

## Common mistakes

- Storing entire API responses verbatim without domain modeling.
- Using SwiftData as a general key-value or document store.
- Persisting secure credentials in the object graph.

## Related concepts

- [Separation of Concerns](/concepts/separation_of_concerns.md)
- [SwiftData vs Core Data](/concepts/swiftdata_vs_core_data.md)
- [Repositories](/concepts/repositories.md)
