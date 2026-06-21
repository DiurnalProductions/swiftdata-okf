---
id: swiftdata.one_to_many
type: concept
title: One-to-Many
description: Collections of related objects owned or grouped by a parent model.
tags: [swiftdata, relationships]
prerequisites:
  - swiftdata.one_to_one
related:
  - swiftdata.many_to_many
  - swiftdata.cascade_behavior
  - swiftdata.relationship_costs
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**One-to-many** relationships expose an array of related objects on the "one" side and typically a back-reference on the "many" side. This is the workhorse pattern for parent/child graphs like trips and bucket list items.

## Mental model

The parent's array is a live view into related objects—not a copied list. Insert children, set their inverse, or append to the parent's collection; SwiftData wires identity links. Fetching the parent does not always load all children immediately; relationship faulting affects performance.

Choose delete rules carefully when the parent owns children.

## Example

```swift
@Model
final class Trip {
    var name: String
    @Relationship(deleteRule: .cascade, inverse: \BucketListItem.trip)
    var items: [BucketListItem] = []
}

@Model
final class BucketListItem {
    var title: String
    var trip: Trip?
}
```

## Common mistakes

- Appending items without inserting them into the context.
- Omitting inverse properties on the many side.
- Loading thousands of children eagerly when only counts are needed.

## Related concepts

- [Many-to-Many](/concepts/many_to_many.md)
- [Cascade Behavior](/concepts/cascade_behavior.md)
- [Relationship Costs](/concepts/relationship_costs.md)
