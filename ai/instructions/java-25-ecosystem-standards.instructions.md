---
name: java-25-ecosystem-standards
description: "Use when writing, reviewing, refactoring, testing, or configuring Java 25+ applications, Spring Boot, Quarkus, Maven, Gradle, Mockito, Testcontainers, and JUnit 6+."
applyTo: "**/*.java,**/pom.xml,**/build.gradle,**/build.gradle.kts,**/application*.yml,**/application*.yaml,**/*.kt"
---

# Java 25+ Ecosystem Standards

## Scope and priorities

Apply to Java source/tests, build files, and Spring Boot/Quarkus configuration. Preserve public contracts, repository conventions, and supported runtime unless explicitly changed. Verify actual Java/framework/JUnit/Mockito/Testcontainers versions before using version-specific APIs. Conflict priority: user requirements, repository conventions, these standards, general style. Not for OpenAPI, README approval, or documentation language.

## Architecture & coding standards

- Use records for immutable DTOs/value objects unless identity, mutability, inheritance, or framework needs require classes. Use `instanceof`/`switch` pattern matching and switch expressions to remove casts, flags, or nesting; use sealed types for closed hierarchies and exhaustively handle variants.
- Default to virtual threads for I/O-bound/blocking work; define timeout, cancellation, and failure behavior; never use them for CPU scaling or pin them with long `synchronized`/native calls. Use structured concurrency for dependent task groups when supported.
- Separate validation, orchestration, persistence, and presentation. Use constructor injection and stateless components by default; make necessary state/lifecycle/thread-safety explicit.
- Prefer standard facilities; use Lombok/MapStruct only when established or clearly reducing repetition. Avoid global mutable state, needless reflection, and blocking in reactive flows.

## Stream API standards

- Use streams for declarative, non-mutating transformation/query pipelines (filter, map, group, sort, aggregate, short-circuit search). Use loops when mutation, complex control flow, early stateful decisions, or measured primitive-loop performance makes them clearer or materially faster.
- Use `java.util.stream.Gatherers` (built-in, or reusable named implementations for custom windowing, folding, scanning, filtering) instead of stateful behavior via side-effecting lambdas or terminal collectors.
- Keep gatherers and all pipeline lambdas free of externally visible side effects: no mutation of collections, fields, atomics, counters, I/O, logs, or shared state in `map`, `filter`, `flatMap`, `peek`, `forEach`, or gatherers. Preserve encounter order unless a documented operation requires unordered processing. Prefer terminal collectors or `Optional`/primitive results over lambda mutation; use `forEach` only at an explicit external boundary (rendering, notification, persistence).
- Stay allocation-conscious: avoid needless `map`/`boxed`; prefer `IntStream`/`LongStream`/`DoubleStream`, primitive reductions, and specialized collectors; avoid accidental intermediate collections.
- No parallel streams by default. Parallelize only after confirming sufficient independent work, splittability, ordered semantics, thread safety, and measurable benefit; never pass blocking or shared-mutable operations to one. Use virtual threads or structured concurrency for blocking I/O, not `parallelStream()`.
- When performance is measurable or sensitive, verify data volume and cost before adding or keeping a pipeline; benchmark representative inputs, not micro-benchmarks.
- Require non-null stream sources: `Objects.requireNonNull(...)` for required parameters/dependencies; `Stream.empty()`, `Optional.empty()`, or `Collections::empty...` for legitimately absent data.
- Handle null elements explicitly: `Stream.ofNullable(...)` for a known optional element; `filter(Objects::nonNull)` only when absent elements are intentionally permitted and not representable as `Optional`. Never silently include `null` in maps/collections.
- Validate or normalize inputs before `map`/`flatMap`; prefer `Optional` at genuine absence boundaries; avoid `Optional.map` chains that hide malformed or duplicate data. If a custom gatherer/collector accepts null elements, document that contract and test it.
- Define terminal-result nullability: prefer `toList()`, empty primitive/container results, or `Optional` for zero-or-one; never use `null` for absence expressible structurally. No `Optional.get()` without prior presence validation; no mapping absence to `null` without an explicit API contract.

## Spring Boot 4+ patterns

- Follow repository-supported Spring Boot 4+/Quarkus conventions; do not upgrade frameworks as unrelated work.
- Use constructor injection only, never field `@Autowired` or setter injection. Define validated immutable-record configuration with `@ConfigurationProperties`, not mutable beans or scattered `@Value`.
- Keep web, application, domain, and infrastructure boundaries visible; use ports/interfaces at actual external boundaries, not everywhere.
- Use Spring Data repositories and versioned Flyway/Liquibase migrations; never rely on automatic production DDL generation.
- Disable Open-Session-in-View; load needed data within explicit transactions and avoid lazy loading in REST response paths.
- Use declarative HTTP clients through `@HttpExchange` for external REST communication. Define timeouts, error mapping, idempotency, and retry policies explicitly.
- Handle REST errors centrally with `@RestControllerAdvice` and RFC 7807 `ProblemDetail`; never leak stack traces, credentials, or sensitive payloads.
- Validate OAuth2/OIDC tokens with issuer, signature, audience, expiry, and clock-skew checks. Map roles and claims explicitly and authorize according to least privilege.
- Instrument relevant business and infrastructure boundaries with Micrometer Observability. Use consistent metric names, tracing context, and structured logs without secrets or personal data.
- Account for AOT and GraalVM Native Image compatibility: prefer static configuration and register required reflection, proxy, or resource hints explicitly.
- Deny protected endpoints by default. Never disable TLS verification, CSRF, token validation, or authorization for tests or local development.

## Testing standards: AssertJ, Mockito, JUnit 6+, and Testcontainers

### Assertion style and test philosophy

- Use AssertJ as the only assertion library; no classic JUnit assertions (`assertEquals`, `assertTrue`, `assertFalse`, `assertNull`, `assertNotNull`, `assertThrows`).
- Prefer fluent chaining reading as one behavioral statement, e.g. `assertThat(result).isNotNull().extracting(Result::items).asList().containsExactly(expectedItem)`.
- Use type-specific assertions: `assertThat(items).isEmpty()`, not `assertThat(items.size()).isEqualTo(0)`; prefer `isTrue()`, `isFalse()`, `isNull()`, `isNotNull()`, `containsExactly(...)`, `hasSize(...)`.
- Add `as(...)`/`describedAs(...)` before the terminal assertion when failure messages benefit from domain meaning, and include parameterized case data.
- Use `assertThatThrownBy(...)` for expected exceptions (chain type, message, cause, fields); `assertThatCode(...)` to verify no exception or when the type is not the subject.
- Use `assertSoftly(...)` for multiple independent attributes of one result; regular chaining when one failure makes later checks meaningless.

### JUnit 6+

- Use JUnit 6+ as the default test framework; use extensions (`@ExtendWith(...)`) for infrastructure concerns (time control, mocking, system integration) only when they add real value. Avoid JUnit 4 patterns: `@RunWith`, `@Before`, `@After`, `@Ignore`, `@Category`, rules.
- Use lifecycle annotations (`@BeforeEach`, `@AfterEach`, `@BeforeAll`, `@AfterAll`) only for lifecycle-bound setup/cleanup; no hidden global state or implicit ordering.
- Prefer `@TestInstance(Lifecycle.PER_METHOD)`; use `PER_CLASS` only for intentionally stateful, documented, thread-safe classes.
- Use JUnit's native virtual-thread support for I/O-heavy or blocking test workloads; avoid long blocking paths and ensure deterministic cleanup.
- One scenario, one expected outcome, one failure mode per test; minimal fixtures.
- Use `@Tag` or project naming to separate unit, integration, smoke, or slow tests without implicit execution dependencies.
- Use explicit ordering only when the domain requires it. Configure parallel execution only for suites designed for it (isolated resources, no shared mutable state, documented synchronization); use `@ResourceLock` for shared non-thread-safe infrastructure (file systems, ports, broker state).

### Parameterized tests

- Default to parameterized tests for boundary values, validation rules, equivalence classes, and cross-product behavior.
- Prefer type-safe providers over ad hoc arrays or loose maps; model multi-dimensional cases as records, e.g. `record ValidationCase(String input, String expectedOutput, boolean shouldFail) {}`, via `@MethodSource` returning `Stream<Arguments>` or `Stream<ValidationCase>` (use for complex or computed data).
- For single values use `@ValueSource`, `@EnumSource`, or a focused `@MethodSource` rather than broad combinatorial sets.
- Keep parameter sets small and named by scenario (`validEmail`, `missingDomain`, `tooLongUsername`); avoid opaque positional arguments; use record names, `Arguments.of(...)`, and helper factories for meaningful failure messages.

### Nested tests

- Use `@Nested` classes to group scenarios by behavior, state, or boundary (not framework lifecycle): the outer class names the subject, inner classes the context, e.g. `CustomerServiceTests` with `whenCustomerExists`, `whenCustomerDoesNotExist`, `whenBalanceIsInsufficient`.
- One behavior dimension per nested class; avoid deep hierarchies; use domain language, not helper or method names; shared setup in outer classes, scenario setup in inner classes.

### Mockito

- Initialize with `@ExtendWith(MockitoExtension.class)` and `@MockitoSettings(strictness = Strictness.STRICT_STUBS)`; remove unused stubs.
- Mock only slow, nondeterministic, external, or independently owned collaborators; use real records, value objects, collections, and pure domain logic. Remove collaborators not part of observable behavior.
- Use `when(...).thenReturn(...)` for stable stubs, `thenThrow(...)` for failure paths, `verify(...)` only for meaningful external side effects.
- Keep matchers type-safe and consistent per invocation. Avoid broad `any()`, deep stubs, `reset`, private/static mocking, and `verifyNoMoreInteractions` without a justified legacy exception.
- Use `ArgumentCaptor` only when the captured value is part of the behavior under test. Mock records or sealed types only at real external boundaries.

### Testcontainers and integration tests

- Use Testcontainers for real database, broker, cache, or service integration instead of semantically different in-memory substitutes.
- Prefer `@ServiceConnection`; alternatively use `@DynamicPropertySource` with `DynamicPropertyRegistry` to register container configuration before application context initialization.
- Control container lifecycles through Testcontainers/JUnit. Use class-level lifecycle for immutable shared fixtures and method-level lifecycle for stateful or isolation-critical tests.
- Ensure container isolation through dedicated databases, schemas, topics, or cleanup strategies. Pin images and use meaningful readiness checks instead of `latest` or arbitrary sleeps.
- Use reusable containers only for explicitly enabled local feedback loops. Never rely on reuse in CI, and keep tests correct when reuse is disabled.
- Start container tests only for integration behavior; test business logic with fast unit tests and test framework wiring, serialization, transactions, and security with appropriate slice or integration tests.

## Code style & guardrails

- Manage dependency versions through existing BOMs, version catalogs, or parent builds. Do not suppress compiler, static analysis, or test failures without a documented reason and clear scope.
- Run the narrowest relevant test first, then the module suite, then the usual verification task when practical.
- Test affected success, validation, authorization, timeout, cancellation, persistence, and external-service failure paths.
- Avoid obsolete Java, Spring, Quarkus, JUnit, or Mockito patterns, broad security scopes, mutable shared fixtures, and flaky timing assumptions. Do not duplicate production logic in tests.
