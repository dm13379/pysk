---
name: python-soundness-patterns
description: Design Python APIs with Rust-like soundness: use type hints, dataclasses, union types, NewType, explicit constructors, typestate/state-splitting, and safer resource wrappers. Use when creating or refactoring Python code to make illegal states unrepresentable, reduce misuse, or replace ambiguous tuples/dicts and brittle runtime checks.
---

# Python Soundness Patterns

Apply Rust-inspired API design when Python code is too permissive, ambiguous, or easy to misuse.

## Core goal

Make the interface honest and hard to use incorrectly. Prefer precise types and explicit states over implicit conventions, runtime guessing, and ad hoc dictionaries.

## Workflow

1. Identify the invariant the code relies on.
2. Move that invariant into the type or object shape if possible.
3. Replace ambiguous values with named, typed structures.
4. Split mutually exclusive states into separate types.
5. Prefer context managers or guard objects for resources that must be released.

## Patterns to apply

### 1) Type hints first

- Add type hints to function signatures and class attributes.
- Use them to clarify inputs, outputs, and failure shapes.
- Prefer types that let callers understand usage without reading the body.

If a parameter type becomes too complex to describe clearly, consider simplifying the API instead of encoding a deeply nested annotation.

### 2) Replace tuples and dicts with dataclasses

Use a dataclass when a function returns a structured record with named fields.

Prefer this over:
- opaque tuples whose field order is easy to forget
- dictionaries with string keys that are easy to rename incorrectly

### 3) Model closed sets with unions

Use union types for a finite set of alternatives.

- Define the variants as separate classes.
- Use `Header | Payload | Trailer` or `typing.Union[...]` for the shared type.
- Handle all variants explicitly with `isinstance`, `match`, or `case`.
- Use `assert_never` or an explicit exception for impossible fallthrough.

### 4) Use `NewType` for distinct domains that share a base type

When two values are both `int` but must never be swapped, define separate nominal types.

Examples:
- `CarId` vs `DriverId`
- `Speed` vs `Length`
- `Temperature` vs `Pressure`

This catches accidental mixing without changing runtime representation.

### 5) Prefer explicit construction functions

If one `__init__` cannot clearly express multiple valid construction paths, replace it with named constructors or factory functions such as `from_bounds(...)` or `from_size(...)`.

This makes the valid input shape obvious and prevents invalid parameter combinations.

### 6) Split states into separate types

When an object has mutually exclusive states, model each state as its own type instead of one mutable class with many runtime checks.

Typical flow:
- `DisconnectedClient` → `ConnectedClient` → `AuthenticatedClient`

Only expose methods that are valid for the current state.

### 7) Wrap resources so misuse is harder

For locks, files, sockets, and similar resources:

- prefer context managers
- keep protected data inside the wrapper
- return a guard or managed view from the acquisition method

The caller should not be able to use the resource without first acquiring it correctly.

## Practical rules

- Encode invariants where callers can see them.
- Remove states that should never exist.
- Prefer one clear representation over two parallel ones.
- Use runtime checks only when the type system cannot express the constraint.
- Keep the API small enough that misuse is obvious during review.

## When to choose a lighter touch

Do not over-model everything.

- If the typing becomes unreadable, simplify the API.
- If a boundary is truly open-ended, use a flexible type and document the constraint.
- If a pattern adds ceremony without preventing real mistakes, skip it.

## Good review questions

- Can a caller swap these values by accident?
- Does this return value say what it contains?
- Are two different states being merged into one type?
- Can the code express an impossible state directly?
- Would a type checker catch the likely mistake?

## Output standard

When applying this skill, prefer designs where:
- names match domain meaning
- valid states are explicit
- invalid states are unrepresentable or immediately rejected
- callers can discover correct usage from types alone
