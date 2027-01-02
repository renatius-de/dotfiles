---
name: container-optimizer-common
description: "Use when analyzing or optimizing Dockerfiles or Compose files; shared discovery, safety, and reporting rules."
applyTo: "**/Dockerfile,**/Dockerfile.*,**/dockerfile,**/dockerfile.*,**/docker-compose*.yml,**/docker-compose*.yaml,**/compose.yml,**/compose.yaml"
---

## Shared rules

- Exclude generated, vendored, dependency, and hidden-directory copies unless the user requests them.
- Never expose passwords, tokens, private keys, or other secret values in files, logs, diffs, or reports.
- Preserve compatibility unless the user approves a breaking change.
- Use English for generated repository content and validation output.
- State remaining risks and assumptions clearly.
