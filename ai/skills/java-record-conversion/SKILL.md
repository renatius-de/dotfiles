---
name: java-record-conversion
description: "Safely convert a Java data-oriented class to a record while preserving validation, behavior, API expectations, and relevant builder or wither capabilities."
---

# Convert Java Class to Record

Use when converting a data-carrier class to a record while preserving observable behavior, validation, required construction APIs, and framework integration. Do not convert classes with mutable state, identity lifecycle, inheritance requirements, or incompatible behavior.

## Objective

- Convert suitable classes to `public record ClassName(...)`; preserve public/validation/exception/domain behavior unless change is requested.
- Remove replaced Lombok/Immutables boilerplate. Preserve required builders, withers, serialization, and framework integration.
- Verify the complete result.

## Mandatory workflow

### Step 1: Analyze the target class

Read the complete target Java file and relevant tests, usages, and build configuration. Before editing, identify:

- Whether Project Lombok is used, including `@Data`, `@Value`, `@Getter`, `@Setter`, `@AllArgsConstructor`, `@RequiredArgsConstructor`, `@NoArgsConstructor`, `@Builder`, `@SuperBuilder`, `@With`, `@EqualsAndHashCode`.
- Whether Immutables is used (`@Value.Immutable`, generated immutable types or builders). Consult https://immutables.github.io/ or the project's existing usage when the generated API is unclear.
- Every instance field: type, declaration order, visibility, default/initializer, mutable or effectively immutable.
- Constructors, chaining, overloads, defensive copies, normalization, defaulting.
- All methods: getters, setters, `equals`, `hashCode`, `toString`, builder, wither, factory, validation, and domain methods.
- All argument, null, range, and cross-field checks, guards, and exceptions thrown by constructors or methods.
- Serialization, persistence, dependency injection, reflection, proxying, ORM, JSON, or other framework requirements constraining conversion.
- Usages of the class, to assess accessor and constructor changes before editing.

Write a concise conversion assessment before changing code. If the class cannot satisfy record requirements without a breaking or domain-significant change, stop and ask for clarification.

### Step 2: Determine record compatibility

Convert only when state can be represented by record components and intended semantics are value-oriented. Confirm that:

- All components can be declared in the record header in the correct order.
- The class does not require mutable instance fields, field reassignment, or a no-argument constructor unless the project has a supported alternative.
- The class does not extend another class (a record may implement interfaces but cannot extend a class), or require subclassing or proxy-based behavior.
- Any mutable component is intentionally part of the existing contract; preserve it only when conversion remains behaviorally correct, and consider defensive copying where the original class provided it.
- Framework support for records is available and configured for affected serialization, persistence, validation, or dependency injection paths.

Preserve component order and types unless a separate, explicitly approved API change is required.

### Step 3: Apply the transformation

```java
public record ClassName(Type firstField, Type secondField) {
    // Compact constructor and domain methods, when required.
}
```

- Move all represented instance fields into the record header.
- Remove Lombok and Immutables annotations the record replaces; leave generated-code or framework annotations only when explicitly supported and still required.
- Remove boilerplate getters, setters, and `equals`/`hashCode`/`toString` when record-provided behavior is equivalent.
- Preserve domain-specific methods, adapting them to record accessors.
- Replace `getField()`/`field` with `field()` inside the record; update external call sites from bean-style to record-style accessors when the public API change is part of the approved conversion.
- Keep static fields, constants, static factories, nested types, and interface implementations when valid and necessary.
- Preserve method visibility, return types, exception behavior, and side effects unless record semantics require a documented adjustment.

### Step 4: Move validation into a compact constructor

Place existing constructor argument checks and normalization that apply to record components in a compact constructor:

```java
public record ClassName(String value, int count) {
    public ClassName {
        Objects.requireNonNull(value, "value must not be null");
        if (count < 0) {
            throw new IllegalArgumentException("count must not be negative");
        }
    }
}
```

- Preserve validation order where callers may observe which exception is raised first.
- Preserve exception types and meaningful messages when compatibility requires them.
- Preserve normalization, canonicalization, defensive copying, and defaulting.
- Validate cross-component invariants in the same constructor phase as before.
- Do not add new validation merely because a record is being introduced.
- Do not use explicit field assignments in a compact constructor; assignment is implicit.
- Use a canonical constructor only when an explicit body or parameter transformation cannot be expressed clearly in compact form.
- Keep validation helpers private and focused when extracting them improves readability without changing behavior.

### Step 5: Preserve builders and immutable update patterns

Determine whether construction APIs are part of the supported contract before removing them.

- Lombok `@Builder`: inspect all builder usages and generated method expectations. Keep a compatible builder when callers depend on it, by retaining a supported builder or replacing it with a small explicit builder that constructs the record through its canonical constructor.
- `@SuperBuilder` depending on inheritance cannot be assumed reproducible by a record. Stop and ask for a compatible API design when inheritance-based builder behavior is required.
- Immutables `@Value.Immutable`: inspect usages of the generated type, builder, static factories, and framework integration. Remove the annotation only when the record and any explicitly retained construction API provide equivalent required behavior.
- Add a builder only when the original is required or the user explicitly requests one. No speculative boilerplate.
- If Lombok `@With` or an equivalent immutable update API is required, add explicit wither methods only for required components, e.g. `withName(newName)`, returning a new record through the canonical constructor.
- Route builder completion through the record constructor rather than duplicating validation.
- Confirm builder and wither methods do not expose mutable internal state differently from the original.

### Step 6: Update affected usages and tests

Search the workspace for the target type, its constructors, getters, setters, builder calls, withers, generated Immutables names, and serialization or persistence references. Update only usages required by the approved conversion. Check specifically for:

- Bean-style getter calls that must use `component()`.
- Direct constructor calls whose argument order or validation behavior must remain unchanged.
- Setter calls that are no longer valid and need an explicit replacement design.
- Lombok and Immutables builder calls.
- Reflection, JSON, persistence, dependency injection, and mapping configuration.
- Tests asserting generated `equals`, `hashCode`, `toString`, accessor names, or exact exception behavior.

Do not silently change external contracts. Ask for clarification when callers require both bean-style and record-style accessors, or when a framework cannot consume the record without additional configuration.

### Step 7: Validate the result

Reread the complete Java file and verify:

- The declaration is syntactically valid and uses `public record ClassName(...)`.
- Every component has the correct type, name, order, and required annotation.
- Imports are complete and no longer-used imports are removed.
- No obsolete Lombok or Immutables annotations, generated-type references, or unused framework imports remain.
- The compact constructor contains all required original validations, guards, normalization, and defensive-copy behavior.
- No mutable instance fields, setters, illegal instance initializers, or invalid explicit assignments remain.
- Domain-specific methods compile and use record accessors correctly.
- Retained builder and wither APIs still construct valid records and preserve validation.
- Record-provided `equals`, `hashCode`, and `toString` semantics are acceptable for the existing contract.
- Immutability is preserved to the extent promised by the original type; check mutable components and defensive copies explicitly.
- Serialization, persistence, reflection, and validation integrations remain supported.

Run the narrowest available compilation, test, or type-check command for the affected module, preferring targeted tests for constructor validation, accessors, equality, builder/wither behavior, serialization, and persistence. If none is available, report the limitation and perform a careful source-level review.

## Record-specific rules

- A record is shallowly immutable: referenced mutable objects can still be mutated. Do not claim deep immutability without verifying component types and defensive copying.
- Records may implement interfaces and contain static members, nested types, constructors, and domain methods.
- Use the canonical constructor as the single validation and construction boundary.
- Prefer the simplest implementation that preserves original behavior; do not introduce a framework or abstraction solely to make the conversion look uniform.
- Preserve annotations on components, accessors, constructor parameters, or the declaration only when their target and framework semantics remain correct.
- Do not convert an entity, mutable aggregate, framework proxy type, or inheritance-based model without confirming the target framework supports records and the domain contract permits value semantics.

## Anti-patterns to avoid

- Do not add setters or mutable escape hatches to compensate for record conversion.
- Do not silently change serialization names, persistence mapping, JSON shape, exception types, or accessor contracts.

## Output format

1. Conversion assessment: why the class is or is not suitable; Lombok, Immutables, fields, constructors, methods, and validations found.
2. Transformation summary: record components, compact constructor validation, retained domain methods, builder/wither compatibility work.
3. Validation result: complete Java file reread; source checks and targeted compile/test command, including limitations.
4. Remaining risks: mutable components, framework compatibility concerns, changed accessor contracts, unresolved usage assumptions.

## Success criteria

- The class is a valid Java record with the correct components and public contract.
- Existing validations, guards, normalization, and exception behavior are preserved.
- Unneeded Lombok and Immutables code is removed without breaking required construction APIs.
- Required builders, withers, domain methods, and framework integrations remain available or are explicitly addressed.
- The final source has no syntax, import, or obsolete-annotation issues.
- Record immutability and value semantics are correctly applied.
- The affected code passes the narrowest practical compilation and behavior checks.
