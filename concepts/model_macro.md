---
type: Concept
title: "@Model"
description: "The @Model macro transforms a Swift class into a SwiftData-persistent type."
tags: [swiftdata, models, macro]
prerequisites:
  - concepts/object_graphs
  - "swift-okf:concepts/classes"
  - "swift-okf:concepts/protocols"
related:
  - concepts/stored_properties
  - concepts/model_identity
  - concepts/schema_evolution
resource: "https://developer.apple.com/documentation/swiftdata"
timestamp: 2026-07-06
---

## Summary

`@Model` marks a class as persistent, synthesizing storage metadata, change tracking, and relationship support. Model types must be classes; the macro registers a schema version used by `ModelContainer`.

## Mental model

Think of `@Model` as opting a class into the object graph system. The macro expands to make properties observable to SwiftData, enforces supported types, and connects the type to migration machinery. You declare *what* to persist; SwiftData decides *how* to map it to storage. From iOS 18 / macOS 15, `#Unique` declares compound uniqueness constraints and `#Index` declares indexes directly inside the model body.

Models are reference types with identity—ideal for graphs with relationships and incremental updates.

## Example

```swift
import SwiftData

@Model
final class Note {
    var title: String
    var body: String
    var createdAt: Date

    init(title: String, body: String) {
        self.title = title
        self.body = body
        self.createdAt = .now
    }
}
```

## Common mistakes

- Applying `@Model` to structs, actors, or enums.
- Storing unsupported types without transformers or breaking them into stored primitives.
- Heavy logic in `@Model` classes instead of domain services or repositories.

## Related concepts

- [Stored Properties](/concepts/stored_properties.md)
- [Model Identity](/concepts/model_identity.md)
- [Schema Evolution](/concepts/schema_evolution.md)
