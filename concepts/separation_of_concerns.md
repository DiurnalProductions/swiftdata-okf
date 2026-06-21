---
id: swiftdata.separation_of_concerns
type: concept
title: Separation of Concerns
description: Keeping persistence logic distinct from UI and domain presentation.
tags: [swiftdata, architecture]
prerequisites:
  - swiftdata.repositories
related:
  - swiftdata.mvvm_integration
  - swiftdata.persistence_boundaries
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Separation of concerns** places SwiftData in the data layer while views focus on layout and view models coordinate user intent. Persistence boundaries prevent `@Query` and `save()` from scattering everywhere.

## Mental model

Layers: UI → presentation (view model) → data (repository) → SwiftData context. Views may still use `@Query` for simple CRUD apps, but growing apps benefit from pushing fetches and saves downward. Domain validation lives outside SwiftUI `body`.

Clear boundaries make migrations and concurrency changes localized.

## Example

```swift
@Observable
final class TripListModel {
    private let repository: TripRepository

    func delete(_ trip: Trip) {
        try? repository.delete(trip)
    }
}
```

## Common mistakes

- Business rules embedded in SwiftUI view `body`.
- Direct `ModelContext` access from every feature module.
- Mixing network DTO mapping with `@Model` types without a mapping layer.

## Related concepts

- [MVVM Integration](/concepts/mvvm_integration.md)
- [Persistence Boundaries](/concepts/persistence_boundaries.md)
- [Repositories](/concepts/repositories.md)
