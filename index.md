---
okf_version: "0.1"
id: swiftdata-okf
name: SwiftData Knowledge Pack
version: "0.1"
description: "OKF knowledge base for SwiftData (models, relationships, queries, persistence, migrations, and architecture)"
tags: [swiftdata, ios, database, persistence, swiftui]
---

# SwiftData Knowledge Pack

SwiftData is **an object graph persistence framework that integrates deeply with Swift and SwiftUI.** It manages connected model objects with stable identity, tracks changes through a `ModelContext`, and persists object graphs to disk when you explicitly save. This pack teaches SwiftData-native mental models—not SQL tables or Core Data syntax comparisons.

## Start Here

If you are new to SwiftData, read concepts in the recommended learning order below. Prerequisites from the **Swift** and **SwiftUI** packs (`swift.classes`, `swiftui.state`, etc.) are assumed where noted.

### Persistence model

* [Object Graphs](/concepts/object_graphs.md) — SwiftData persists connected objects, not rows in tables
* [Persistence Layer](/concepts/persistence_layer.md) — Where SwiftData sits in your app architecture
* [Identity vs Values](/concepts/identity_vs_values.md) — Why persisted objects are not plain structs
* [Persistence Lifecycle](/concepts/persistence_lifecycle.md) — Birth, change, save, and removal of persisted objects

### Models

* [@Model](/concepts/model_macro.md) — Declaring persistent types with the `@Model` macro
* [Stored Properties](/concepts/stored_properties.md) — What SwiftData persists on disk
* [Transient Properties](/concepts/transient_properties.md) — Computed and in-memory-only state on models
* [Model Identity](/concepts/model_identity.md) — Stable identity, uniqueness, and object references

### Containers and contexts

* [ModelContainer](/concepts/model_container.md) — Schema registration and storage configuration
* [ModelContext](/concepts/model_context.md) — The workspace where object graphs live and change
* [Environment Integration](/concepts/environment_integration.md) — Wiring container and context into SwiftUI
* [Save Lifecycle](/concepts/save_lifecycle.md) — When and how changes become durable

### Relationships

* [One-to-One](/concepts/one_to_one.md) — Single associated object references
* [One-to-Many](/concepts/one_to_many.md) — Collections of related objects
* [Many-to-Many](/concepts/many_to_many.md) — Bidirectional many-sided associations
* [Inverse Relationships](/concepts/inverse_relationships.md) — Keeping both sides of a link consistent
* [Cascade Behavior](/concepts/cascade_behavior.md) — What happens when related objects are deleted

### Queries

* [Fetch Descriptors](/concepts/fetch_descriptors.md) — Imperative fetch configuration
* [@Query](/concepts/query_macro.md) — Declarative SwiftUI-driven fetches
* [Filtering](/concepts/filtering.md) — Predicate-based object selection
* [Sorting](/concepts/sorting.md) — Ordering fetch results
* [Reactive Updates](/concepts/reactive_updates.md) — How queries stay in sync with the context

### CRUD operations

* [Insertion](/concepts/insertion.md) — Adding new objects to the graph
* [Updates](/concepts/updates.md) — Mutating tracked properties
* [Deletion](/concepts/deletion.md) — Removing objects and relationship cleanup
* [Save Semantics](/concepts/save_semantics.md) — Explicit persistence and rollback behavior

### Migrations

* [Schema Evolution](/concepts/schema_evolution.md) — How model definitions become stored schemas
* [Migration Stages](/concepts/migration_stages.md) — Versioned migration plans
* [Compatibility](/concepts/compatibility.md) — Lightweight vs complex schema changes
* [Migration Strategies](/concepts/migration_strategies.md) — Choosing and implementing migration paths

### Concurrency

* [ModelContext Ownership](/concepts/model_context_ownership.md) — One context per logical workspace
* [MainActor Considerations](/concepts/main_actor_considerations.md) — UI-bound context usage
* [Background Operations](/concepts/background_operations.md) — Off-main persistence work
* [Synchronization](/concepts/synchronization.md) — Merging changes across contexts

### SwiftUI integration

* [Environment Propagation](/concepts/environment_propagation.md) — Passing context through the view tree
* [Reactive UI Updates](/concepts/reactive_ui_updates.md) — Automatic refresh when data changes
* [Query-Driven Views](/concepts/query_driven_views.md) — Building lists and detail UIs from `@Query`
* [State Interaction](/concepts/state_interaction.md) — Combining `@Query`, `@State`, and model edits

### Performance

* [Lazy Loading](/concepts/lazy_loading.md) — When related objects are materialized
* [Relationship Costs](/concepts/relationship_costs.md) — Memory and fetch impact of graph traversal
* [Memory Considerations](/concepts/memory_considerations.md) — Keeping large graphs manageable
* [Fetch Efficiency](/concepts/fetch_efficiency.md) — Targeted fetches and batching patterns

### Architecture

* [Repositories](/concepts/repositories.md) — Encapsulating persistence behind a boundary
* [Separation of Concerns](/concepts/separation_of_concerns.md) — Keeping UI free of storage details
* [MVVM Integration](/concepts/mvvm_integration.md) — View models that orchestrate model access
* [Dependency Injection](/concepts/dependency_injection.md) — Supplying container and context to features

### Comparison concepts

* [SwiftData vs Core Data](/concepts/swiftdata_vs_core_data.md) — Overlap, differences, and migration mindset
* [Object Graph vs Relational Thinking](/concepts/object_graph_vs_relational.md) — Why tables are the wrong metaphor
* [Persistence Boundaries](/concepts/persistence_boundaries.md) — What belongs in SwiftData vs elsewhere

## Recommended learning order

1. **Foundation** — [Object Graphs](/concepts/object_graphs.md) → [Identity vs Values](/concepts/identity_vs_values.md) → [Persistence Layer](/concepts/persistence_layer.md) → [Persistence Lifecycle](/concepts/persistence_lifecycle.md)
2. **Models** — [@Model](/concepts/model_macro.md) → [Stored Properties](/concepts/stored_properties.md) → [Transient Properties](/concepts/transient_properties.md) → [Model Identity](/concepts/model_identity.md)
3. **Runtime** — [ModelContainer](/concepts/model_container.md) → [ModelContext](/concepts/model_context.md) → [Environment Integration](/concepts/environment_integration.md) → [Save Lifecycle](/concepts/save_lifecycle.md)
4. **Relationships** — [One-to-One](/concepts/one_to_one.md) → [One-to-Many](/concepts/one_to_many.md) → [Inverse Relationships](/concepts/inverse_relationships.md) → [Many-to-Many](/concepts/many_to_many.md) → [Cascade Behavior](/concepts/cascade_behavior.md)
5. **Queries** — [Fetch Descriptors](/concepts/fetch_descriptors.md) → [Filtering](/concepts/filtering.md) → [Sorting](/concepts/sorting.md) → [@Query](/concepts/query_macro.md) → [Reactive Updates](/concepts/reactive_updates.md)
6. **CRUD** — [Insertion](/concepts/insertion.md) → [Updates](/concepts/updates.md) → [Deletion](/concepts/deletion.md) → [Save Semantics](/concepts/save_semantics.md)
7. **SwiftUI** — [Environment Propagation](/concepts/environment_propagation.md) → [Reactive UI Updates](/concepts/reactive_ui_updates.md) → [Query-Driven Views](/concepts/query_driven_views.md) → [State Interaction](/concepts/state_interaction.md)
8. **Migrations** — [Schema Evolution](/concepts/schema_evolution.md) → [Migration Stages](/concepts/migration_stages.md) → [Compatibility](/concepts/compatibility.md) → [Migration Strategies](/concepts/migration_strategies.md)
9. **Concurrency** — [ModelContext Ownership](/concepts/model_context_ownership.md) → [MainActor Considerations](/concepts/main_actor_considerations.md) → [Background Operations](/concepts/background_operations.md) → [Synchronization](/concepts/synchronization.md)
10. **Performance** — [Lazy Loading](/concepts/lazy_loading.md) → [Relationship Costs](/concepts/relationship_costs.md) → [Memory Considerations](/concepts/memory_considerations.md) → [Fetch Efficiency](/concepts/fetch_efficiency.md)
11. **Architecture** — [Repositories](/concepts/repositories.md) → [Separation of Concerns](/concepts/separation_of_concerns.md) → [MVVM Integration](/concepts/mvvm_integration.md) → [Dependency Injection](/concepts/dependency_injection.md)
12. **Perspective** — [Object Graph vs Relational Thinking](/concepts/object_graph_vs_relational.md) → [SwiftData vs Core Data](/concepts/swiftdata_vs_core_data.md) → [Persistence Boundaries](/concepts/persistence_boundaries.md)
