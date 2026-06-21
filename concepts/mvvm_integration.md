---
id: swiftdata.mvvm_integration
type: concept
title: MVVM Integration
description: Coordinating SwiftData models with view models and SwiftUI views.
tags: [swiftdata, architecture, mvvm, swiftui]
prerequisites:
  - swiftdata.repositories
  - swiftdata.separation_of_concerns
  - swiftui.state
related:
  - swiftdata.dependency_injection
  - swiftdata.state_interaction
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**MVVM integration** uses view models to translate user actions into repository calls while views bind to `@Query` or view model state. Models remain persistence entities; view models handle presentation logic.

## Mental model

`@Model` objects are not view models—they are persisted graph nodes. View models expose formatted strings, validation state, and commands. Simple screens may skip view models and use `@Query` directly; complex flows inject a view model with repository dependencies.

Save orchestration and error alerts often live in the view model.

## Example

```swift
@Observable
final class TripEditorModel {
    var name: String = ""
    private let repository: TripRepository

    func save() throws {
        try repository.add(name: name)
    }
}
```

## Common mistakes

- Putting SwiftUI-specific types inside `@Model` classes.
- Duplicating all model fields in view models permanently.
- View models creating their own `ModelContainer` per instance.

## Related concepts

- [Dependency Injection](/concepts/dependency_injection.md)
- [State Interaction](/concepts/state_interaction.md)
- [Repositories](/concepts/repositories.md)
