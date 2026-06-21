---
id: swiftdata.stored_properties
type: concept
title: Stored Properties
description: Properties persisted by SwiftData on model types.
tags: [swiftdata, models, properties]
prerequisites:
  - swiftdata.model_macro
related:
  - swiftdata.transient_properties
  - swiftdata.schema_evolution
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Stored properties** are primitive fields, enums, codable value blobs, and relationship references that SwiftData writes to its backing store. Property types and optionality define the schema.

## Mental model

Each stored property becomes part of the model's schema. Supported types include `String`, numeric types, `Date`, `Data`, `Bool`, and relationship collections. Changing a stored property marks the object dirty in the context.

Prefer explicit defaults and optional semantics that match your migration story.

## Example

```swift
@Model
final class Recipe {
    var name: String
    var servings: Int
    var isFavorite: Bool = false
    var tags: [String] = []
    @Relationship var ingredients: [Ingredient] = []
}
```

## Common mistakes

- Adding non-persisted computed properties without marking them transient when needed.
- Using reference types that are not `@Model` without a persistence strategy.
- Large binary blobs in frequently fetched models without lazy relationship patterns.

## Related concepts

- [Transient Properties](/concepts/transient_properties.md)
- [Schema Evolution](/concepts/schema_evolution.md)
- [@Model](/concepts/model_macro.md)
