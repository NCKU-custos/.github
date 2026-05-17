# Security policy

## Reporting a vulnerability

**Do not open a public issue.** Vulnerabilities are reported through GitHub's private vulnerability reporting on the affected repository.

1. Navigate to the relevant repo (or pick any Custos repo if unsure which).
2. Click **Security** → **Report a vulnerability**.
3. Fill in the form with reproduction steps, impact assessment, and any suggested mitigation.

We will acknowledge receipt within **3 business days** and aim for an initial assessment within **10 business days**. Coordinated disclosure timelines are negotiated case-by-case based on severity and ecosystem impact.

## Scope

In scope:
- Code in any public Custos repository (`custos-interfaces`, `custos-bringup`, `custos-perception`, `custos-control`, `custos-navigation`, `custos-simulation`, `custos-hardware`, `custos-infra`).
- Pre-built Docker images published to `ghcr.io/NCKU-custos/`.
- Documentation that could mislead a reader into an insecure configuration.

Out of scope:
- The proprietary `custos-novatek-sdk-wrapper` repository (private; report via internal channels).
- Third-party dependencies (Pixhawk firmware, NOVATEK SDK, ROS2 core) — report upstream.
- Speculative issues without a demonstrated impact path.

## Safe harbor

We will not pursue legal action against good-faith security researchers who follow this policy and avoid privacy violations, service disruption, or destruction of data while researching.

## Supported versions

Public Custos repos are pre-1.0 during initial bring-up. Security fixes are released against the latest tag on `main`. Once 1.0 ships, the latest minor of the latest major line receives security updates.
