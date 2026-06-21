---
id: swiftdata.repositories
type: concept
title: Repositories
description: Encapsulating SwiftData access behind a domain-facing API.
tags: [swiftdata, architecture, repositories]
prerequisites:
  - swiftdata.model_context
  - swiftdata.save_semantics
related:
  - swiftdata.separation_of_concerns
  - swiftdata.dependency_injection
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

A **repository** abstracts persistence operations—fetch, insert, update, delete, save—behind methods named for domain use cases rather than exposing `ModelContext` to every layer.

## Mental model

Views and view models call `tripRepository.upcoming()` instead of building `FetchDescriptor` inline. The repository owns context usage, error mapping, and batching. This boundary keeps SwiftData types from spreading across the entire app and eases testing with in-memory containers.

Repositories do not replace `ModelContext`—they orchestrate it.

## Example

```swift
struct TripRepository {
    let context: ModelContext

    func upcoming() throws -> [Trip] {
        let descriptor = FetchDescriptor<Trip>(
            sortBy: [SortDescriptor(\.startDate)]
        )
        return try context.fetch(descriptor)
    }

    func add(name: String) throws {
        context.insert(Trip(name: name))
        try context.save()
    }
}
```

## Common mistakes

- Thin wrappers that leak descriptors anyway.
- Repositories that hold UI-specific `@Query` logic.
- One giant repository for all models without feature boundaries.

## Related concepts

- [Separation of Concerns](/concepts/separation_of_concerns.md)
- [Dependency Injection](/concepts/dependency_injection.md)
- [MVVM Integration](/concepts/mvvm_integration.md)
