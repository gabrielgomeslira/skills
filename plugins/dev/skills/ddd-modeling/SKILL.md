---
name: ddd-modeling
description: Apply Domain-Driven Design to model a business domain - ubiquitous language, subdomains, bounded contexts, aggregates, entities, value objects and domain events. Use when designing a new domain or service, splitting a monolith, defining service boundaries, or when the business logic is complex and tangled.
---

# DDD Modeling

Use DDD where the business logic is genuinely complex. For CRUD-heavy areas, say so and keep it simple.

## Strategic design

### 1. Ubiquitous language
- Interview the user about the business. Collect terms and their exact meaning.
- Produce a glossary. Flag words that mean different things to different people ("account", "order", "customer") - they usually signal different contexts.

### 2. Subdomains
Classify each area:
- **Core** - competitive advantage; invest the most design effort here.
- **Supporting** - needed but specific to the business; keep it simple.
- **Generic** - solved problems (auth, billing, email); buy or use a library.

### 3. Bounded contexts
- Draw boundaries where the language or the model changes.
- Each context owns its data and model. No other context writes to its tables.
- Map relationships between contexts: customer/supplier, conformist, anti-corruption layer, shared kernel, published language, open host service.

```mermaid
graph LR
  Sales -- "OrderPlaced (event)" --> Fulfillment
  Billing -- "ACL" --> LegacyERP
```

## Tactical design

- **Entity** - has identity that persists over time (`Order`, `Customer`).
- **Value object** - defined by its values, immutable, self-validating (`Money`, `Email`, `Address`). Prefer these over primitives.
- **Aggregate** - a cluster of objects changed together as one consistency unit, with a single root. Rules:
  - Keep aggregates small.
  - Reference other aggregates by ID, not by object.
  - One transaction modifies one aggregate.
  - Invariants are enforced inside the aggregate root's methods.
- **Domain event** - something that happened, named in the past tense (`OrderPlaced`, `PaymentFailed`). Use them to integrate aggregates and contexts with eventual consistency.
- **Domain service** - logic that does not belong to one entity.
- **Repository** - loads and saves whole aggregates; one per aggregate root.

## Output

1. Glossary
2. Subdomain classification
3. Context map (diagram + relationship types)
4. For the core context: aggregates with their invariants, commands they accept, events they emit
5. Suggested module/folder structure for the code
6. Open questions for domain experts

## Rules

- Model behavior, not just data: methods like `order.cancel(reason)` instead of setters.
- Do not let the database schema or framework drive the domain model.
- Question boundaries with the user; getting contexts wrong is expensive later.
