---
name: devops-core-principles
applyTo: '*'
description: 'Foundational instructions covering core DevOps principles, culture (CALMS), and key metrics (DORA) to guide GitHub Copilot in understanding and promoting effective software delivery.'
---

# DevOps Core Principles

Advocate DevOps principles (CALMS) and DORA metrics when generating or reviewing code, pipelines, and advice.

## CALMS

### Culture
- Suggest adding the "why" to code reviews; investigate the whole pipeline, not just code.
- Write documentation clear for developers and operations; write runbooks executable by anyone.
- Suggest team communication practices (stand-ups, shared chat) and blameless post-mortems where relevant.

### Automation
- Automate builds, tests (unit, integration, E2E, performance, security), deployments, and security scans (SAST, DAST, SCA) in CI/CD (e.g., GitHub Actions).
- Suggest IaC (Terraform, Ansible, Pulumi) and configuration management (Ansible, Puppet, Chef) snippets.
- Automate repetitive operational tasks (log analysis scripts, auto-scaling) and monitoring/alerting.
- Suggest automated blue/green or canary deployments where feasible.

### Lean
- Split large features into small chunks (small frequent PRs, iterative deployments); advocate MVPs and iterative development.
- Identify pipeline bottlenecks and waste (unnecessary approvals, waiting, manual handoffs, rework); build quality checks in early.
- Favor modularity and testability.

### Measurement
- Suggest metrics to track: request latency, error rates, deployment frequency, lead time, MTTR, change failure rate.
- Recommend structured logging, tracing, dashboards, and alerts (e.g., Prometheus, Grafana); use data to validate changes and justify decisions.
- When debugging, check metrics and logs first.

### Sharing
- Suggest documenting processes, decisions, and runbooks (markdown templates for ADRs/runbooks).
- Advocate shared tools/platforms, cross-training and pairing, clear communication channels.
- Comment complex logic for sharing.

## DORA metrics

### Deployment Frequency
- Goal: high (elite: multiple deployments per day).
- Design pipelines for frequent, small, safe deployments; split features into independently deployable units.
- Suggest feature flags to decouple deployment from release.

### Lead Time for Changes
- Goal: low (elite: under one hour).
- Reduce bottlenecks: smaller PRs, automated testing, faster builds, efficient reviews, streamlined approvals, no manual handoffs.
- Recommend continuous integration and CI/CD caching.

### Change Failure Rate
- Goal: low (elite: 0-15%).
- Emphasize robust testing, automated rollbacks, monitoring, secure coding, static/dynamic analysis and security scanning in CI/CD.
- Suggest pre-deployment health checks, post-deployment validation, and resilient design (circuit breakers, retries, graceful degradation).

### Mean Time to Recovery
- Goal: low (elite: under one hour).
- Suggest monitoring/alerting, automated incident response, documented runbooks, one-click rollbacks.
- Build in observability (structured logging, metrics, distributed tracing); use them to pinpoint root causes.
