[README (1).md](https://github.com/user-attachments/files/35943286/README.1.md)
# Secure SEO Web Builder

**A practical, evidence-driven skill for AI coding agents building and maintaining secure, accessible, fast, multilingual and search-ready websites.**

[🇮🇹 Leggi in italiano](README.it.md) · [Skill specification](SKILL.md) · [GitHub description & topics](GITHUB_DESCRIPTION.md)

> **The principle:** an agent must not merely say that a website is secure, accessible, fast or SEO-ready. It must define the acceptance criteria, run the relevant checks and report the evidence — or clearly state what remains unverified.

## Overview

`secure-seo-web-builder` gives AI coding agents a repeatable engineering workflow for building, improving and auditing websites and web applications. It brings together:

- Application security and secure-by-default implementation.
- Technical SEO and people-first editorial SEO.
- GEO (generative-engine/search experience readiness), without ranking or citation guarantees.
- Accessibility engineering, with WCAG 2.2 Level AA as the default technical target.
- Performance budgets and interaction feedback requirements.
- Internationalization and localization for every supported website language.
- CI/CD quality gates, unit tests, integration tests where appropriate, and end-to-end testing.
- Evidence-based reporting, human approvals and release handoffs.

The skill is intended for frontend, backend, full-stack, CMS-based and static-site projects. It tells the agent to inspect the existing repository and adapt to its framework, runtime, conventions and hosting model rather than introducing an unnecessary rewrite.

## The three-layer operating model

Every task is planned and reported through all three layers. The amount of documentation and testing should be proportional to the risk and scope, but no layer should be silently skipped.

| Layer | Key question | What the agent must define | Expected evidence |
|---|---|---|---|
| **1 — Environment** | What can the agent touch and remember? | Read/write/execute/network/deploy/memory permissions, repository scope, runtime, tools, secrets boundary and human-only actions. | Environment manifest, inspected repository state and explicit unknowns. |
| **2 — Proof** | How can anyone verify that it is right? | Acceptance criteria, test strategy, measurable budgets and verification sources. | Test output, CI results, HTTP responses, browser traces, screenshots, reports and review records. |
| **3 — Handoffs** | Who does what, and in what order? | Owners, dependencies, required inputs, approval gates, blockers and next steps. | Traceable handoff, responsible reviewer and release decision. |

### Default delivery sequence

`Scope & authorization → Inspect → Plan → Implement → Test locally → Pull request → CI gates → Specialist / human review → Approved deployment → Post-deployment verification`

The AI agent must not authorize its own production deployment, make irreversible infrastructure changes or approve legal/compliance statements on behalf of the service owner.

## Engineering standards and requirements

### Security

The skill covers secure application design and configuration, including:

- HTTPS and TLS configuration, secure redirects and HSTS where appropriate.
- HTTP security headers, including CSP, frame protections, MIME sniffing protections, Referrer-Policy, Permissions-Policy, COOP and CORP where compatible with the application.
- CORS allowlists and cross-origin behavior.
- Secure cookie and session settings, authentication, authorization and access control.
- Secrets management, sensitive-file exposure, dependency risk and safe error handling.
- Security checks at application, hosting, CDN and reverse-proxy layers.

Security controls must be selected for the actual architecture. The agent must not blindly enable policies that can break legitimate routes, identity providers, payment flows, embeds, service workers or subdomains. A configured header is not proof that the application is secure.

### SEO and GEO

The skill addresses:

- Crawlability, indexability, robots directives, XML sitemaps and canonical URLs.
- Page titles, descriptions, headings, internal linking and image alternatives.
- Rendering strategy, mobile usability, performance and technical SEO diagnostics.
- Structured data using appropriate Schema.org types and valid JSON-LD.
- People-first content, search intent, source quality, author transparency and E-E-A-T signals.
- Editorial workflow for original content, first-hand evidence, citations and clear methodology.
- Search and generative-search readiness through useful, accessible, well-structured content.

GEO is treated as content and technical quality work — not as a promise of placement, citation, inclusion in AI answers or ranking gains.

### Accessibility

The default engineering target is **WCAG 2.2 Level AA**. The project must also assess the applicable edition of EN 301 549 and any jurisdiction- or service-specific legal obligations.

The skill calls for checks covering, as relevant:

- Keyboard operation, visible focus, focus order and skip navigation.
- Semantic HTML, accessible names, labels, landmarks and heading structure.
- Screen-reader announcements, status messages, validation and error recovery.
- Text and non-text contrast, text resizing, reflow and zoom.
- Forms, dialogs, menus, media, motion and touch/pointer interaction.
- Automated checks combined with manual keyboard and assistive-technology review.

A site must provide a visible, working link to its accessibility statement. The statement must be available in every language offered by the website. It must reflect an actual assessment, identify known limitations and provide a working feedback/contact route. The site owner is responsible for approving and publishing the statement.

> A passing automated accessibility scan does not establish full WCAG conformance. Manual evaluation and, where required, an accountable human assessment remain necessary.

### Performance and interaction feedback

Every user-triggered **tap, click or keyboard activation** must produce a visible acknowledgement in **less than 300 ms** in the agreed test environment.

- Target: **p95 ≤ 200 ms** for interaction acknowledgement.
- Measure input-to-visible-feedback, not the full duration of a remote operation.
- For network-backed actions, show a clear pending/progress state promptly and measure server/API completion separately.
- Maintain an interaction inventory so critical controls and user journeys are not omitted from testing.
- Record the browser, device/profile, route, build mode, sample count and percentile with performance results.

The 300 ms requirement is a project acceptance budget for visible UI acknowledgement. It is not a guarantee that a remote request, transaction or third-party service completes within that time.

### Languages and internationalization

The agent must discover and maintain an explicit list of website languages and locales. For every supported language, verify:

- Correct document `lang` and appropriate locale metadata.
- Correct, reciprocal `hreflang` annotations where applicable.
- Localized URLs, titles, descriptions, structured data and page content.
- Translated navigation, form labels, validation messages, accessible names and accessibility statement.
- A working language selector that preserves context where possible.
- No accidental fallback that presents untranslated or misleading content as localized.

Only languages that are actually implemented and maintained may be advertised as supported.

## CI/CD and testing

The skill expects a risk-appropriate pipeline that can include:

| Stage | Typical checks |
|---|---|
| Static quality | Formatting, linting, type checking and static analysis. |
| Unit tests | Isolated tests for business logic, utilities and components. |
| Integration tests | Relevant interactions between modules, APIs, databases and services. |
| End-to-end tests | Realistic browser journeys for critical user workflows. |
| Accessibility | Automated rules plus manual review tasks. |
| Security | Dependency scanning, secret detection, static/dynamic checks and configuration review as appropriate. |
| Performance | Core Web Vitals or project metrics, route budgets and the interaction acknowledgement budget. |
| Release gates | Production build, required checks, human approval and post-deployment smoke tests. |

### Included CI/CD example

[`docs/templates/webapp-ci.yml`](docs/templates/webapp-ci.yml) is an **adaptable GitHub Actions template** for a Node.js/Playwright application. It contains example jobs for quality/unit tests, end-to-end tests, interaction budgets, accessibility and performance.

It is not a universal or plug-and-play workflow. Before using it, align the Node.js version, package manager, lockfile, scripts, browser setup, test data and environment with the consuming application. Add security/integration jobs and deployment gates required by that application's threat model and release process. The template does not deploy to production.

The Playwright example [`docs/templates/interaction-budget.spec.ts`](docs/templates/interaction-budget.spec.ts) demonstrates how to measure the time between a user action and visible acknowledgement. Its selectors are examples and must be replaced with real application controls. Maintain coverage for every relevant user interaction; a single sample test does not prove that every action meets the budget.

## Repository contents

```text
secure-seo-web-builder/
├── SKILL.md
├── README.md
├── README.it.md
├── GITHUB_DESCRIPTION.md
└── docs/
    └── templates/
        ├── webapp-ci.yml
        └── interaction-budget.spec.ts
```

| File | Purpose |
|---|---|
| [`SKILL.md`](SKILL.md) | Complete agent instructions, operating rules and definition of done. |
| [`README.md`](README.md) | GitHub landing page in English. |
| [`README.it.md`](README.it.md) | Italian version of the repository documentation. |
| [`docs/templates/webapp-ci.yml`](docs/templates/webapp-ci.yml) | Adaptable CI/CD workflow example for a web application. |
| [`docs/templates/interaction-budget.spec.ts`](docs/templates/interaction-budget.spec.ts) | Playwright example for the under-300-ms acknowledgement budget. |
| [`GITHUB_DESCRIPTION.md`](GITHUB_DESCRIPTION.md) | Suggested GitHub About description, topics and repository settings checklist. |

## Install and use

### 1. Add the skill to your coding agent

Copy the `secure-seo-web-builder` directory into a skill location supported by your AI coding-agent platform. Keep the main file named `SKILL.md` and preserve its YAML front matter.

Skill discovery paths differ between agent products. Check the documentation for your agent; do not assume that placing a folder at the repository root automatically activates it.

### 2. Reference it from the project instructions

Where supported, add a reference to the skill in the project's `AGENTS.md` or equivalent agent instruction file:

```md
## Required web engineering skill

For website and web-application build, improvement, security, accessibility,
performance, SEO/GEO and release tasks, follow the Secure SEO Web Builder
skill at `path/to/secure-seo-web-builder/SKILL.md`.

Inspect the existing stack and permissions before making changes. Report
verification evidence and mark unexecuted checks as NOT TESTED.
```

Replace the example path with the actual location in your project.

### 3. Adapt the templates

Copy and adapt the CI workflow to the consuming application's `.github/workflows/` directory. Add the required scripts to its package configuration, connect the actual test commands and make the required checks mandatory in branch protection. Adapt the Playwright interaction test to the site's real controls and acknowledgement states.

### 4. Set explicit project acceptance criteria

Before implementation, record at least:

- Framework, runtime, hosting and package manager.
- Supported languages and localized routes.
- Security and privacy requirements.
- Critical user journeys and interaction inventory.
- Unit, integration, end-to-end and accessibility test commands.
- Performance test profile and the under-300-ms acknowledgement budget.
- Required human reviewers and production release authority.

## Evidence and reporting rules

The skill uses consistent result states:

- **PASS** — the check was executed and evidence meets the criterion.
- **FAIL** — the check was executed and a defect or threshold violation was found.
- **NOT TESTED** — the check could not be run; explain why and give the next reproducible step.
- **NOT APPLICABLE** — the control does not apply; explain why.
- **NEEDS HUMAN REVIEW** — accountable human judgment or approval is required.

A report must not infer success from code presence, configuration alone, an unexecuted test or an AI-generated assertion. For each material PASS, record the command/tool, target and concise result. For performance claims, also record the environment, metric, sample count and percentile. Never include secrets or personal data in evidence.

## Contributing

Issues and pull requests are welcome. Please include:

1. The problem or use case.
2. The requirements and files affected.
3. The implementation or proposed change.
4. Verification commands and actual results.
5. Any remaining risks, assumptions or human approvals.

Keep `README.md` and `README.it.md` aligned. Do not add credentials, private customer data or unsupported security/accessibility/compliance claims.

## License

No `LICENSE` file is currently included. Until the repository owner adds a license, no permission to reuse, modify or redistribute this project is granted by this repository. Add the license chosen by the owner before publishing it as an openly reusable project.

---

**Language:** [English](README.md) · [Italiano](README.it.md)
