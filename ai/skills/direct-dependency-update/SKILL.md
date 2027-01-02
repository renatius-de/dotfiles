---
name: direct-dependency-update
description: "Safely identify, update, and verify direct Maven and Gradle dependencies with mandatory CVE scanning and transitive-dependency safeguards."
---

# Update Direct Maven and Gradle Dependencies

Use when reviewing/updating direct dependencies in Maven POMs, Gradle Groovy/Kotlin build files, or version catalogs, without changing build behavior.
Repository build-file policy is defined in `../../instructions/maven-gradle-build-configuration.instructions.md`; vulnerability, directness, and update rules are defined in `../../instructions/maven-gradle-dependency-updates.instructions.md`.

## Scope and non-negotiable boundary

- Inspect/update only dependencies explicitly declared in project Maven/Gradle configuration.
- Never add a transitive dependency directly to a build file merely because a vulnerability scanner reports it.
- Never change a transitive dependency through an override, exclusion replacement, resolution strategy, dependency constraint, or forced version unless the user explicitly promotes that library to a direct dependency.
- If a transitive vulnerability cannot be fixed through a safe direct-dependency update, report the path, affected component, and remediation options. Do not silently add an override.
- BOM/platform/catalog management is not a direct declaration; the project must explicitly declare the dependency in the relevant configuration.
- Preserve existing repositories, plugin management, scopes, configurations, exclusions, classifiers, platforms, and version-catalog structure unless the requested update requires a documented change.

## Required workflow

### 1. Establish the build contract

Before editing, read relevant build/wrapper files, settings, catalogs, parent POMs, BOM imports, dependency management, and repository instructions.

Determine:

- whether the project uses Maven, Gradle Groovy DSL, Gradle Kotlin DSL, or more than one
- the Maven or Gradle wrapper version and supported Java version
- the module or subproject owning each dependency declaration
- whether versions are declared inline, in Maven properties, a parent POM, a Gradle platform, `libs.versions.toml`, or another existing catalog
- applicable build profiles, source sets, test configurations, plugins, repositories, and CI verification tasks
- compatibility requirements and whether the update is patch, minor, or major

If the owning build file, version source, supported runtime, or compatibility contract is unclear, ask one focused clarification question before editing. Do not guess a version or build command.

### 2. Inventory direct dependencies only

Build the inventory from declarations in the owning configuration files.

Maven:

- inspect `<dependencies>` in relevant `pom.xml` files, including `groupId`, `artifactId`, `version`, scope, optionality, classifier, exclusions, and inherited or managed versions
- distinguish project declarations from dependencies shown only by `mvn dependency:tree`
- use `mvn dependency:tree` and `mvn help:effective-pom` as supporting evidence, not as permission to edit transitive dependencies
- account for multi-module parent/child POM ownership before changing a shared property or managed version

Gradle:

- inspect direct declarations (`implementation`, `api`, `compileOnly`, `runtimeOnly`, test and project-specific configurations)
- inspect `build.gradle`, `build.gradle.kts`, `settings.gradle`, `settings.gradle.kts`, and `gradle/libs.versions.toml` where applicable
- use `./gradlew dependencies` and `./gradlew dependencyInsight` to understand resolution, but do not treat resolved transitive entries as direct declarations
- preserve the catalog's aliases, bundles, platforms, constraints, and plugin declarations

Record each candidate with declaration file, configuration or scope, coordinates, current version source, resolved version, and whether the proposed change is direct. Stop and report any candidate that cannot be classified confidently.

### 3. Establish a pre-update security baseline

Before every update, scan the relevant module and lockfile/resolved graph using the project's configured security tooling:

- Maven OWASP Dependency-Check, e.g. `mvn dependency-check:aggregate` or the configured verification task
- Gradle OWASP Dependency-Check, e.g. `./gradlew dependencyCheckAnalyze`
- GitHub Dependabot alerts and security updates, when repository access is available
- Snyk via the project's configured command, e.g. `snyk test`, when part of the workflow
- another approved native or CI security scanner already defined by the repository

Do not invent scanner configuration, credentials, suppression files, or severity thresholds. If no scanner is configured, use the least invasive available command and report what was and was not covered. Never print tokens, credentials, private URLs, or full secret-bearing configuration.

Record baseline findings: component, CVE/advisory identifier, severity, affected version range, reachable path when available, and direct or transitive. Prioritize critical and high severity, but do not ignore lower severity when the update changes the affected graph.

### 4. Identify safe candidate versions

- Maven: use the configured `org.codehaus.mojo:versions-maven-plugin`, commonly `mvn versions:display-dependency-updates` and, where appropriate, `mvn versions:display-plugin-updates`
- Gradle: use the configured `com.github.ben-manes.versions` plugin's `dependencyUpdates` task, commonly `./gradlew dependencyUpdates`
- Gradle version catalogs: update the existing version key in `gradle/libs.versions.toml` only when the alias is a direct dependency used by the target project
- confirm candidates and breaking changes via official release notes, changelogs, migration guides, and compatibility matrices

Tool output is a candidate list, not approval to update everything. Exclude transitive-only components, plugins, platforms, and unrelated modules unless explicitly in scope. Prefer the newest compatible patch or minor release before considering a major.

### 5. Assess compatibility and breaking-change risk

For each direct candidate:

- check release notes, migration guides, deprecations, required Java or framework versions, changed defaults, and known CVEs
- identify whether the update is patch, minor, or major per the dependency's versioning policy
- inspect the project's usage, configuration, tests, and public API boundaries for affected behavior
- update one dependency or one tightly coupled, documented set at a time; never combine unrelated major updates
- for major updates, stage: update to the latest compatible minor line, migrate deprecated APIs, run focused checks, then evaluate the next major line
- preserve lockfiles and dependency verification metadata per existing practice

Ask for approval before applying a major update that changes public APIs, runtime requirements, persistence behavior, security configuration, or build-system compatibility when the project does not already establish that migration path.

### 6. Apply the smallest direct update

Change only the approved direct dependency's declaration or existing version source. Preserve coordinates, scope/configuration, exclusions, classifiers, aliases, and order unless a documented migration requires change.

- Maven: update the direct declaration or its existing property in the owning POM; do not add a dependency-management override for a transitive component
- Gradle: update the direct declaration or its existing version-catalog key; do not add `resolutionStrategy.force`, a new constraint, or a direct declaration for a transitive component as a workaround
- when a dependency is intentionally promoted from transitive use, obtain explicit approval, add it as a normal direct declaration, and document the reason and ownership
- do not change generated files, caches, or unrelated module build files

### 7. Verify the build and dependency graph

After each update, before another dependency, run the narrowest relevant checks:

1. Resolve or compile the affected Maven module with the wrapper, e.g. `./mvnw -pl <module> -am test` or the documented focused command.
2. Resolve or compile the affected Gradle project with the wrapper, e.g. `./gradlew <project>:test` or the documented focused command.
3. Run focused tests covering integration points, serialization, security, persistence, and public API behavior affected.
4. Inspect the resolved graph with `mvn dependency:tree` or `./gradlew dependencies` and confirm only the intended direct declaration changed.
5. Check for lockfile, dependency-verification, generated metadata, or reproducibility changes required by the existing workflow.

Use wrapper commands and repository-provided tasks. Do not download arbitrary tools or bypass wrappers, verification, TLS/signature checks, dependency locking, or repository security controls to make a build pass.

### 8. Run the mandatory post-update vulnerability scan

Run the same scanner as the baseline (step 3) after every dependency update, even when compilation and tests pass.

Compare with the baseline. Confirm the targeted CVE is resolved or reduced as expected, no new critical or high-severity vulnerability was introduced, and the result covers the affected module. A clean build is not evidence of a clean vulnerability scan.

If a vulnerability remains:

- prioritize a compatible direct-dependency update for critical and high-severity findings
- determine whether the finding is direct or transitive and preserve that classification
- do not suppress, force, exclude, or override a transitive vulnerability without explicit approval and a documented, time-bounded exception with an accountable owner
- document for any approved exception: affected versions, exploitability or reachability evidence, compensating controls, owner, expiry or review date, issue or advisory reference
- report unavailable scanner data, rate limits, offline databases, and false-positive review needs instead of claiming resolution

### 9. Review and report

Before finalizing, reread every changed build file and review the diff for:

- accidental changes to transitive dependencies
- new direct declarations not explicitly approved
- changes to scopes, configurations, exclusions, platforms, repositories, or plugin behavior
- lockfile or verification metadata drift
- major-update API or runtime risks
- leaked credentials or scanner output containing secrets

Report each updated direct dependency with declaration location, old and new version, update type, reason, and validation result. Report direct and transitive security findings separately. Include commands run, scanner coverage, unavailable checks, exceptions, and remaining risks.

## Decision rules

- Treat critical and high CVEs as priority work, but never bypass compatibility, integrity, or verification controls.
- Ask for clarification when ownership, version source, directness, compatibility, scanner coverage, or exception authority is materially unclear.

## Expected output

Report in this order:

1. **Dependency inventory**: build system, affected modules, direct declarations, version sources, excluded transitive-only candidates.
2. **Security baseline**: scanner, command, coverage, direct and transitive findings, prioritized CVEs.
3. **Update assessment**: candidate versions, release and compatibility evidence, update type, breaking-change risks, approvals.
4. **Implementation summary**: changed build files, direct dependencies updated, preserved configuration, any explicitly approved promotion to direct dependency.
5. **Validation result**: build and focused-test commands, dependency-graph comparison, lockfile or verification changes, post-update scan comparison.
6. **Exceptions and remaining risks**: unresolved vulnerabilities, documented exceptions, unavailable checks, assumptions, follow-up owners.
