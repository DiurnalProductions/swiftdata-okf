---
id: swiftdata.one_to_one
type: concept
title: One-to-One
description: Single associated object references between model types.
tags: [swiftdata, relationships]
prerequisites:
  - swiftdata.model_macro
  - swiftdata.model_context
related:
  - swiftdata.one_to_many
  - swiftdata.inverse_relationships
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

A **one-to-one** relationship links one model instance to at most one instance of another type via an optional or required reference property. SwiftData maintains the link as an object reference in the graph.

## Mental model

One-to-one is the simplest edge in the graph: `Person.profile` → `Profile`. The inverse may be `Profile.person`. You navigate directly without collection wrappers. Cardinality is enforced by modeling—use optionals when the link may be absent.

Deleting or reassigning one side affects the other according to delete rules and inverse configuration.

## Example

```swift
@Model
final class Person {
    var name: String
    @Relationship(inverse: \Profile.person)
    var profile: Profile?
}

@Model
final class Profile {
    var bio: String
    var person: Person?
}
```

## Common mistakes

- Modeling one-to-one as a one-to-many with a single element array.
- Forgetting the inverse, leaving dangling references.
- Replacing the related object without removing the old link.

## Related concepts

- [One-to-Many](/concepts/one_to_many.md)
- [Inverse Relationships](/concepts/inverse_relationships.md)
- [Cascade Behavior](/concepts/cascade_behavior.md)
