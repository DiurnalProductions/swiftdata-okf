---
id: swiftdata.many_to_many
type: concept
title: Many-to-Many
description: Bidirectional associations where multiple instances relate to multiple instances.
tags: [swiftdata, relationships]
prerequisites:
  - swiftdata.one_to_many
related:
  - swiftdata.inverse_relationships
  - swiftdata.relationship_costs
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Many-to-many** links connect collections on both sides—students and courses, tags and articles. SwiftData models this with array relationships and inverses rather than a separate join table you manage manually.

## Mental model

Each side holds an array of related objects; inverses keep the graph consistent when you append or remove links. Think graph edges, not SQL junction tables—though the store may still normalize underneath.

Deletion rules are nuanced: removing one tag should not necessarily delete all articles.

## Example

```swift
@Model
final class Article {
    var title: String
    @Relationship(inverse: \Tag.articles)
    var tags: [Tag] = []
}

@Model
final class Tag {
    var name: String
    var articles: [Article] = []
}
```

## Common mistakes

- Using cascade delete on both sides, destroying unrelated objects.
- Duplicating link objects instead of sharing identity across the graph.
- Expecting ordered many-to-many without explicit ordering properties.

## Related concepts

- [Inverse Relationships](/concepts/inverse_relationships.md)
- [Relationship Costs](/concepts/relationship_costs.md)
- [One-to-Many](/concepts/one_to_many.md)
