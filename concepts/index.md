# Concepts

* [Background Operations](background_operations.md) - Performing persistence work off the main thread with isolated ModelContexts.
* [Cascade Behavior](cascade_behavior.md) - Delete rules that govern what happens to related objects when a parent is removed.
* [Compatibility](compatibility.md) - Lightweight versus complex schema changes and automatic migration eligibility.
* [Deletion](deletion.md) - Removing model instances from the context and store.
* [Dependency Injection](dependency_injection.md) - Supplying ModelContainer, ModelContext, and repositories to features.
* [Environment Integration](environment_integration.md) - Connecting ModelContainer and ModelContext to the SwiftUI environment.
* [Environment Propagation](environment_propagation.md) - How ModelContainer and ModelContext flow through the SwiftUI view hierarchy.
* [Fetch Descriptors](fetch_descriptors.md) - Imperative configuration for fetching model objects from a context.
* [Fetch Efficiency](fetch_efficiency.md) - Patterns for minimizing store access and object materialization.
* [Filtering](filtering.md) - Selecting subsets of the object graph with predicates.
* [Identity vs Values](identity_vs_values.md) - Persisted SwiftData objects have stable identity; value semantics do not apply to tracked instances.
* [Insertion](insertion.md) - Adding new model instances to a ModelContext and object graph.
* [Inverse Relationships](inverse_relationships.md) - Pairing relationship properties so both sides of a link stay consistent.
* [Lazy Loading](lazy_loading.md) - Deferred materialization of relationship data in the object graph.
* [MainActor Considerations](main_actor_considerations.md) - Using ModelContext on the main actor for SwiftUI-safe persistence.
* [Many-to-Many](many_to_many.md) - Bidirectional associations where multiple instances relate to multiple instances.
* [Memory Considerations](memory_considerations.md) - Keeping large object graphs and contexts within reasonable memory bounds.
* [Migration Stages](migration_stages.md) - VersionedSchema and SchemaMigrationPlan for multi-step schema upgrades.
* [Migration Strategies](migration_strategies.md) - Choosing lightweight, staged, or custom migration approaches for schema changes.
* [ModelContainer](model_container.md) - Configures schema, storage location, and cloud options for SwiftData.
* [ModelContext](model_context.md) - The active workspace for object graphs, changes, and fetches.
* [ModelContext Ownership](model_context_ownership.md) - Rules for which code owns and operates on a given ModelContext.
* [Model Identity](model_identity.md) - How SwiftData distinguishes and tracks individual model instances.
* [@Model](model_macro.md) - The @Model macro transforms a Swift class into a SwiftData-persistent type.
* [MVVM Integration](mvvm_integration.md) - Coordinating SwiftData models with view models and SwiftUI views.
* [Object Graph vs Relational Thinking](object_graph_vs_relational.md) - Why SwiftData favors navigable object graphs over table-oriented mental models.
* [Object Graphs](object_graphs.md) - SwiftData persists interconnected model objects as an object graph, not relational tables.
* [One-to-Many](one_to_many.md) - Collections of related objects owned or grouped by a parent model.
* [One-to-One](one_to_one.md) - Single associated object references between model types.
* [Persistence Boundaries](persistence_boundaries.md) - Deciding what belongs in SwiftData versus network, files, or ephemeral state.
* [Persistence Layer](persistence_layer.md) - Where SwiftData fits between your app logic, SwiftUI, and on-disk storage.
* [Persistence Lifecycle](persistence_lifecycle.md) - Stages persisted objects pass through from creation to deletion.
* [Query-Driven Views](query_driven_views.md) - Building SwiftUI interfaces primarily powered by @Query fetches.
* [@Query](query_macro.md) - Declarative SwiftUI property wrapper that fetches and observes model data.
* [Reactive UI Updates](reactive_ui_updates.md) - Automatic SwiftUI refresh when SwiftData models change in the context.
* [Reactive Updates](reactive_updates.md) - How SwiftData notifies SwiftUI when the object graph changes.
* [Relationship Costs](relationship_costs.md) - Memory and I/O impact of traversing and maintaining relationship edges.
* [Repositories](repositories.md) - Encapsulating SwiftData access behind a domain-facing API.
* [Save Lifecycle](save_lifecycle.md) - When context changes become durable and how save interacts with the UI.
* [Save Semantics](save_semantics.md) - Explicit persistence, error handling, and transactional behavior of ModelContext.save().
* [Schema Evolution](schema_evolution.md) - How @Model definitions map to versioned schemas that change over time.
* [Separation of Concerns](separation_of_concerns.md) - Keeping persistence logic distinct from UI and domain presentation.
* [Sorting](sorting.md) - Ordering fetch and query results with sort descriptors.
* [State Interaction](state_interaction.md) - Combining @Query, @State, @Bindable, and modelContext in SwiftUI views.
* [Stored Properties](stored_properties.md) - Properties persisted by SwiftData on model types.
* [SwiftData vs Core Data](swiftdata_vs_core_data.md) - Conceptual differences between SwiftData and Core Data persistence models.
* [Synchronization](synchronization.md) - Merging and reconciling changes across ModelContext instances.
* [Transient Properties](transient_properties.md) - Non-persisted state on model objects.
* [Updates](updates.md) - Mutating tracked properties on persisted model objects.
