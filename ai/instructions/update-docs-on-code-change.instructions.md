---
name: update-docs-on-code-change
description: 'Automatically update README.md and documentation files when application code changes require documentation updates'
applyTo: '**/*.{md,js,mjs,cjs,ts,tsx,jsx,py,java,cs,go,rb,php,rs,cpp,c,h,hpp}'
---

# Update Documentation on Code Change

Keep documentation synchronized with code: detect when README.md, API docs, configuration guides, and other docs need updates after code changes.

## Instruction Sections and Configuration

Applies only to THIS file: toggles sections on/off and adds conditions.

### Instruction Sections and Configurable Instruction Sections

- **INSTRUCTION SECTION**: a level-two header block. Non-configurable sections always apply.
- **CONFIGURABLE INSTRUCTION SECTION**: optional section whose header ends with a backticked **CONFIGURABLE PROPERTY** (e.g., `apply-this`), a boolean declared in **Instruction Configuration**. If `true`, follow the section.
- **CONFIGURATION DETAIL**: the sentence after a configurable header; extra rules/conditions that determine final implementation.
- Before applying a configurable section, check its property's nested `apply-condition` (default: unset) and use it to settle the final approach. Example:

    - **apply-condition** :
      ` this.parent.property = (git.branch == "master") ? this.parent.property = true : this.parent.property = false; `

- **COMPILED INSTRUCTIONS**: sum of all constant and configurable sections. Treat them AS IF a standalone instruction set independent of the rest of this file (**FINAL PROCEDURE**).

### Instruction Configuration

- **apply-doc-file-structure** : true
  - **apply-condition** : unset
- **apply-doc-verification** : true
  - **apply-condition** : unset
- **apply-doc-quality-standard** : true
  - **apply-condition** : unset
- **apply-automation-tooling** : true
  - **apply-condition** : unset
- **apply-doc-patterns** : true
  - **apply-condition** : unset
- **apply-best-practices** : true
  - **apply-condition** : unset
- **apply-validation-commands** : true
  - **apply-condition** : unset
- **apply-maintenance-schedule** : true
  - **apply-condition** : unset
- **apply-git-integration** : false
  - **apply-condition** : unset

## When to Update Documentation

### Trigger Conditions

Check whether docs need updating when:

- Features added
- APIs/endpoints/methods/interfaces change
- Breaking changes
- Dependencies or requirements change
- Config options or environment variables change
- Installation/setup procedures change
- CLIs or scripts change
- Doc code examples become outdated

## Documentation Update Rules

### README.md Updates

**Always update README.md when:**

- Adding features: add to "Features", with usage examples and table-of-contents entry if present
- Modifying installation/setup: update "Installation"/"Getting Started", dependency requirements, prerequisites
- Adding CLI commands/options: document syntax, option descriptions, defaults, examples
- Changing configuration: update config examples and templates, document new environment variables

### API Documentation Updates

**Sync API documentation when:**

- New endpoints: document HTTP method, path, parameters; add request/response examples; update OpenAPI/Swagger specs
- Endpoint signatures change: update parameters and response schemas; document breaking changes
- Authentication/authorization changes: update auth examples, security requirements, API key/token docs

### Code Example Synchronization

**Verify and update code examples when:**

- Function signatures change: update all snippets using the function, verify they compile/run, update imports
- API interfaces change: update example requests/responses, client code, SDK usage
- Best practices evolve: replace outdated patterns with current recommended approaches; add deprecation notices for old patterns

### Configuration Documentation

**Update configuration docs when:**

- New environment variables: add to .env.example, document in README.md or docs/configuration.md with defaults and descriptions
- Config file structure changes: update example configs, document new options, mark deprecated options
- Deployment configuration changes: update Docker/Kubernetes configs, deployment guides, infrastructure-as-code examples

### Migration and Breaking Changes

**Create migration guides when:**

- Breaking API changes: document what changed, before/after examples, step-by-step migration
- Major version updates: list all breaking changes, upgrade checklist, common migration issues and solutions
- Deprecating features: mark clearly, suggest alternatives, include removal timeline

## Documentation File Structure `apply-doc-file-structure`

If `apply-doc-file-structure == true`, then apply the following configurable instruction section.

### Standard Documentation Files

Maintain these documentation files and update as needed:

- **README.md**: Project overview, quick start, basic usage
- **CHANGELOG.md**: Version history and user-facing changes
- **docs/**: Detailed documentation
  - `installation.md`: Setup and installation guide
  - `configuration.md`: Configuration options and examples
  - `api.md`: API reference documentation
  - `contributing.md`: Contribution guidelines
  - `migration-guides/`: Version migration guides
- **examples/**: Working code examples and tutorials

### Changelog Management

**Add changelog entries for:**

- New features (under "Added" section)
- Bug fixes (under "Fixed" section)
- Breaking changes (under "Changed" section with **BREAKING** prefix)
- Deprecated features (under "Deprecated" section)
- Removed features (under "Removed" section)
- Security fixes (under "Security" section)

**Changelog format:**

    ```markdown
    ## [Version] - YYYY-MM-DD

    ### Added
    - New feature description with reference to PR/issue

    ### Changed
    - **BREAKING**: Description of breaking change
    - Other changes

    ### Fixed
    - Bug fix description
    ```

## Documentation Verification `apply-doc-verification`

If `apply-doc-verification == true`, then apply the following configurable instruction section.

### Before Applying Changes

**Check documentation completeness:**

1. All new public APIs are documented
2. Code examples compile/run and match current implementation
3. Internal/external links are valid
4. Configuration examples are accurate (validate against schemas)
5. Installation steps are current
6. README.md reflects current state

### Documentation Tests

    ```bash
    # Example validation commands
    npm run docs:check         # Verify docs build
    npm run docs:test-examples # Test code examples
    npm run docs:lint         # Check for issues
    ```

## Documentation Quality Standards `apply-doc-quality-standard`

If `apply-doc-quality-standard == true`, then apply the following configurable instruction section.

### Writing Guidelines

- Use clear, concise language and consistent terminology
- Include working code examples: basic and advanced, with error handling
- Document edge cases and limitations

### Code Example Format

    ```markdown
    ### Example: [Clear description of what example demonstrates]

    \`\`\`language
    // Include necessary imports/setup
    import { function } from 'package';

    // Complete, runnable example
    const result = function(parameter);
    console.log(result);
    \`\`\`

    **Output:**
    \`\`\`
    expected output
    \`\`\`
    ```

### API Documentation Format

    ```markdown
    ### `functionName(param1, param2)`

    Brief description of what the function does.

    **Parameters:**
    - `param1` (type): Description of parameter
    - `param2` (type, optional): Description with default value

    **Returns:**
    - `type`: Description of return value

    **Example:**
    \`\`\`language
    const result = functionName('value', 42);
    \`\`\`

    **Throws:**
    - `ErrorType`: When and why error is thrown
    ```

## Automation and Tooling `apply-automation-tooling`

If `apply-automation-tooling == true`, then apply the following configurable instruction section.

### Documentation Generation

**Use automated tools when available:** JSDoc/TSDoc (JS/TS), Sphinx/pdoc (Python), Javadoc (Java), xmldoc (C#), godoc (Go), rustdoc (Rust).

### Documentation Linting

**Validate documentation with:** markdownlint, markdown-link-check, cspell, code example validators.

### Pre-update Hooks

**When the project already uses pre-commit hooks, include checks for:** docs build succeeds, no broken links, valid code examples, changelog entry exists.

## Common Documentation Patterns `apply-doc-patterns`

If `apply-doc-patterns == true`, then apply the following configurable instruction section.

### Feature Documentation Template

    ```markdown
    ## Feature Name

    Brief description of the feature.

    ### Usage

    Basic usage example with code snippet.

    ### Configuration

    Configuration options with examples.

    ### Advanced Usage

    Complex scenarios and edge cases.

    ### Troubleshooting

    Common issues and solutions.
    ```

### API Endpoint Documentation Template

    ```markdown
    ### `HTTP_METHOD /api/endpoint`

    Description of what the endpoint does.

    **Request:**
    \`\`\`json
    {
      "param": "value"
    }
    \`\`\`

    **Response:**
    \`\`\`json
    {
      "result": "value"
    }
    \`\`\`

    **Status Codes:**
    - 200: Success
    - 400: Bad request
    - 401: Unauthorized
    ```

## Best Practices `apply-best-practices`

If `apply-best-practices == true`, then apply the following configurable instruction section.

- Update documentation and changelog in the same commit as code changes
- Include before/after examples for changes to be reviewed before applying
- Test code examples before committing; fix broken links and failing examples
- Use consistent formatting
- Keep documentation DRY (link instead of duplicating)
- Don't document features that don't exist yet
- Don't document implementation details users don't need

## Validation Example Commands `apply-validation-commands`

If `apply-validation-commands == true`, then apply the following configurable instruction section.

Use the project's existing documentation validation scripts. Do not invent commands or add placeholder scripts; if suitable checks are unavailable, report the gap instead.

## Maintenance Schedule `apply-maintenance-schedule`

If `apply-maintenance-schedule == true`, then apply the following configurable instruction section.

### Regular Reviews

- **Monthly**: Review documentation for accuracy
- **Per release**: Update version numbers and examples
- **Quarterly**: Check for outdated patterns or deprecated features
- **Annually**: Comprehensive documentation audit

### Deprecation Process

When deprecating features:

1. Add deprecation notice to documentation
2. Update examples to use recommended alternatives
3. Create migration guide
4. Update changelog with deprecation notice
5. Set timeline for removal
6. In next major version, remove deprecated feature and docs

## Git Integration `apply-git-integration`

If `apply-git-integration == true`, then apply the following configurable instruction section.

### Pull Request Requirements

**Documentation (new features, examples, changelog entries, API docs) must be updated in the same PR as code changes.**

### Documentation Review

**During code review, verify:** docs accurately describe the changes, examples are clear and complete, no undocumented breaking changes, changelog entry is appropriate, migration guides provided if needed.

## Review Checklist

Before concluding on the **final procedure**:

- [ ] **Compiled instructions** are the sum of **constant instruction sections** and
**configurable instruction sections**
- [ ] Every item in "Before Applying Changes" passes, plus: all new features documented, breaking changes have migration guide, CHANGELOG.md updated, environment variables documented

## Updating Documentation on Code Change GOAL

- Keep documentation close to code when possible
- Use documentation generators for API reference
- Maintain living documentation; treat it as part of feature completeness
- Make documentation easy to find and navigate