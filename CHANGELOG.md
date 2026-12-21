# Changelog

All notable changes to Pure.Authorization.OpenFGA.Model.Abstractions.Serialization.System are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [0.1.0-preview.1.0.0] — 2026-12-21

### Changed

- **Breaking:** Updated the `Pure.Primitives` dependency from 3.8.0 to 4.1.0 and the
  `Pure.Primitives.String.Operations` dependency from 1.8.0 to 2.0.0. The `IString`
  values that reading produces now throw `NotSupportedException` from `Equals`, as they
  already did from `GetHashCode` and `ToString`; compare their `TextValue` instead.

### Fixed

- **Breaking:** Reading a model whose `conditions` key differs from the condition's
  `name` now throws `JsonException` instead of silently keeping only the `name`.
  OpenFGA rejects such a model, and a tuple or relation reference that names the
  condition by its key would no longer find it.
- **Breaking:** Reading a type definition now throws `JsonException` when a relation has
  a non-empty `directly_related_user_types` list but no `this` anywhere in its rewrite,
  instead of silently dropping the list. OpenFGA rejects type restrictions on a relation
  that is not directly assignable. A nested `this` is enough; an empty or missing list
  and metadata of a relation that the type does not define are still accepted, as
  OpenFGA does.
- **Breaking:** A `null` value in a map (`conditions`, a condition's `parameters`, a
  type's `relations` and `metadata.relations`) now throws `JsonException` instead of
  being skipped, as OpenFGA rejects it. A `null` property value is still treated as
  absent.

---

## [0.1.0-preview.0.2.0] — 2026-11-11

### Added

- `net11.0` target framework.

### Changed

- Depends on `Pure.Authorization.OpenFGA.Model.Abstractions` 0.1.0-preview.0.2.0,
  `Pure.Primitives` 3.8.0 and `Pure.Primitives.String.Operations` 1.8.0.

---

## [0.1.0-preview.0.1.0] — 2026-10-23

### Added

- `System.Text.Json` converters between the `Pure.Authorization.OpenFGA.Model.Abstractions`
  0.1.0-preview.0.1.0 interfaces and OpenFGA's JSON:
  **`AuthorizationModelConverter`** (`AuthorizationModel`),
  **`TypeDefinitionConverter`** (`TypeDefinition`, including the relation rewrites and
  `metadata.relations.*.directly_related_user_types`),
  **`SubjectFormConverter`** (`RelationReference`),
  **`ConditionConverter`** (`Condition`),
  **`ConditionParameterTypeConverter`** (`ConditionParamTypeRef`, `TYPE_NAME_*` enum),
  **`TupleConverter`** and **`ConditionalTupleConverter`** (`TupleKey`),
  **`RelationshipConditionConverter`** (`RelationshipCondition`, with `context` kept as a
  `JsonNode`), **`SubjectConverter`** (`type:id`, `type:id#relation`, `type:*`) and
  **`ObjectConverter`** (`type:id`).
- **`AuthorizationOpenFGAModelAbstractionsConverters`** — an `IEnumerable<JsonConverter>`
  bundling all ten converters for registration with `JsonSerializerOptions`.
- Reading accepts both the OpenFGA CLI output and the OpenFGA API output (unpopulated
  fields, `null` values, the proto names `computed_userset` and `tuple_to_userset`);
  writing produces the CLI's shape, which the API accepts.
- Package validation is enabled (`EnablePackageValidation`), with no baseline until the
  first release.
