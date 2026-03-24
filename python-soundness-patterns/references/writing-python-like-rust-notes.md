# Writing Python Like It's Rust — notes

## Main thesis
- Rust changed the author's Python design style.
- Before Rust: dynamic, type-loose Python with no hints, dictionaries everywhere, and stringly typed interfaces.
- After Rust: desire for stricter APIs, fewer misuse paths, and more compile-time-like feedback.

## Clarification of “guarantees”
- The post is not about memory safety in Python.
- It is about soundness: APIs that are hard or impossible to misuse.
- In Rust, misuse usually becomes a compile error.
- In Python, type checkers/IDEs can provide similar fast feedback even though execution is still possible.

## Core ideas
- Use type hints as much as possible.
- Make illegal states unrepresentable.
- The approach is useful for long-lived code and one-shot scripts, because scripts often become long-lived.
- The result is code that is easier to understand and change.

## Type hints section
- Function signatures like `def find_item(records, check)` are opaque.
- Type hints reveal inputs, outputs, and failure shape without reading the body.
- Adding explicit types forces the author to think about the real interface.
- Type hints are better than doc comments for this job because docs drift, while type changes trigger type-checker feedback.
- If a parameter needs many nested hints, simplify the API if possible.

## Dataclasses instead of tuples or dicts
- Returning `Tuple[str, str, int]` hides meaning.
- Returning `Dict[str, Any]` exposes keys but loses count and field types.
- Renaming/removing dict keys is hard to catch mechanically.
- A dataclass gives named fields, typing, IDE autocomplete, and refactoring support.
- Typed alternatives also include `TypedDict` and `NamedTuple`.

## ADTs / union types
- Rust enums model closed sets of variants.
- Pattern matching can force handling all cases.
- This prevents invalid states and runtime errors.
- In Python, model this with separate classes plus a union type.
- Use `isinstance` or `match` to distinguish variants.
- Use an explicit failure branch; in Python 3.11+, `typing.assert_never` is preferable to bare `assert False`.
- Note: `assert False` can disappear under `python -O`.
- Union types are defined outside the classes, reducing coupling.
- Multiple unions can reuse the same class types.
- pyserde can serialize/deserialize union types automatically and supports configurable union tagging.
- The author used unions for ML model configs and versioned config formats to preserve backward compatibility.

## Newtypes
- Distinguish domain-specific IDs or measurements that share a base runtime type.
- Example problem: swapping `car_id` and `driver_id`, both integers, compiles but is semantically wrong.
- `NewType` makes them distinct to the type checker while keeping runtime representation simple.
- Useful for many kinds of IDs and measurements that must not be mixed.

## Construction functions
- Rust often prefers normal functions over overloaded constructors.
- Python lacks constructor overloading, so `__init__` can become a mess when multiple initialization paths exist.
- Named constructors/factory functions such as `from_x1x2y1y2` and `from_tl_and_size` make the source data explicit.
- This prevents invalid parameter combinations.

## Encoding invariants using types
- Many Python classes end up as mutable state machines with runtime assertions.
- The better approach is to model each mutually exclusive state separately.
- Ask whether an invalid state should exist at all.
- Example: unconnected, connected, authenticated clients should be different types.
- A construction function can return `ConnectedClient` only after success.
- Authentication can return `AuthenticatedClient`.
- For closing, Python cannot fully express destructive move semantics.
- A practical workaround is to avoid exposing `close` directly and use a context manager.
- This prevents double-close by construction, though manual misuse is still possible if someone bypasses the protocol.

## Strongly typed bounding boxes
- Bounding boxes are easy to mix up when normalized and denormalized versions share the same shape.
- Split them into separate types.
- To reduce duplication, use composition or inheritance.
- Add runtime validation in `__post_init__` for normalized boxes if needed.
- Provide conversion methods on a base class to move between normalized and denormalized forms.
- For shared methods returning the same concrete type, `typing.Self` is useful.

## Safer mutexes
- Rust mutexes return a guard that unlocks automatically when dropped.
- The protected data lives inside the mutex, so you cannot access it without locking.
- This is safer than many mainstream APIs, including Python, where the lock and protected data are separated.
- Python can improve safety with context managers and a generic wrapper that owns both the value and the lock.
- A `lock()` context manager can yield the protected value and release afterward.
- This still cannot prevent all adversarial misuse, but it makes correct use much easier.

## Closing note
- The author likely uses more patterns than listed, but these are the main ones presented.
- The post invites comments and examples.

## Footnotes
1. Structured doc comments may sometimes be parsed by a type checker, but native type hints are still preferred.
2. ADTs are also called discriminated/tagged unions, sum types, and sealed classes.
3. Newtypes have other use cases beyond the one shown.
4. Splitting client states is an instance of the typestate pattern.
5. Context-manager use does not make misuse impossible if someone manually calls `__exit__`.
