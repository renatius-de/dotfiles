---
name: maven-gradle-build-configuration
description: 'Guidance for maintaining Maven and Gradle build configuration'
applyTo: '**/pom.xml,**/build.gradle,**/build.gradle.kts,**/gradle/libs.versions.toml'
---

# Maven and Gradle Build Configuration

Apply these rules whenever editing a Maven or Gradle build definition or version catalog.

## Required behavior

- Follow build-system best practices and the project's applicable coding and configuration style.
- Declare versions through variables, properties, or version catalog entries. Do not hard-code versions inline.
- Keep related configuration together in one cohesive section rather than scattering related entries across the file.
- Keep configuration as simple as possible, but as complex as necessary to meet the build's requirements.
- Add only dependencies that are actually used by the project.
- Before removing a dependency that appears unused, ask the user whether it should actually be removed. Do not delete it until the user confirms.
