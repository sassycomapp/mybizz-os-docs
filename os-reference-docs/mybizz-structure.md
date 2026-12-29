---
title: "mybizz-structure"
doc-id: "mb-f9263c2f"
updated: "2026-12-28"
type: system
tags: ["documents", "business"]
aliases: ["mb-f9263c2f"]
---
# Mybizz Structure

## Basic definitions

Credo: "simple, secure, robust, fit for purpose"

Work ethic:
Known and proven international industry best practice rules.
never develop custom solutions in place of known best practice
Default to authoritative source of truth with citation
Decisions must be supported by justification and citation where relevant
Do not accept existing precedents as decision

Nomenclature:
"Client" a subscriber to Mybizz
"Customer" a customer of the client
"visitor" an online user of the clients service
"Client Instance", aka App4, the clients separate online business which which is dependent upong the mybizz-master-template, aka App2. App4 has its own private database and is entirely separate from all othere App4 client instances
Multi-tenancy", Mybizz is strictly NOT a multi tenancy.
"Mybizz-Live" is intended to be a UK Private limited company
The term "mybizz" refers generally to all aspects relating to Mybizz-Live, its projects and its operations
"Mybizz-CS" is online business management platform which caters to the  consulting and services vertical, aka mb-3-cs
"Mybizz-Ecom"is online business management platform which caters to the  ecommerce (shopify/ Medusa.js type) vertical, aka mb-4-ecom
"Mybizz-FDA", "Mybizz Front Desk Assistant", aka mb-1-fda, is an AI front desk: it answers enquiries on email, web form, webchat, WhatsApp and SMS, keeps contacts and leads, and books meetings. It takes no payments and handles no trade transactions.
"Mybizz-Subs" is online business management platform which caters to membership and subscription businesses, including subscription boxes, aka mb-2-subs

The Mybizz suite:

| Slug | Product | Kind |
|---|---|---|
| mb-1-fda | Mybizz-FDA, Mybizz Front Desk Assistant | AI solution |
| mb-2-subs | Mybizz-Subs | Platform application |
| mb-3-cs | Mybizz-CS | Platform application |
| mb-4-ecom | Mybizz-Ecom | Platform application |

The suite design and build method are in `C:\dev\project-library-global\docs-platform\project-suite-scope\mybizz-suite-design.md`.

## Mybizz basic business structure

Mybizz takes clients in UK, US, EU, Canada, Mybizz-Live sells its subscriptions to its clients through Paddle.com

The clients do not sell to their customers through Paddle.com

This task and related operations under discussion apply to the clients dealing with their customers and the clients affairs and NOT Mybizz-live transacting with their clients.

The mybizz applications are built in Anvil.works. and client instances are hosted on Hetzner
App1 Is the development environment for App2
App2 is the master-template and is the dependency to App4
App3 is the master for cloning out app4 Client instances
`mb-5-mgmt` is the Mybizz-Live management app for managing mybizz client accounts of every project, etc. It is a project of its own.

App4 has no code of its own. It holds its own data tables in its own PostgreSQL database, in Mybizz's Ubicloud managed PostgreSQL service. App4 runs on the Anvil App Server, on a Mybizz Hetzner application server.

Client instances use only Stripe Payments and Stripe Tax; Mybizz-Live sells its own subscriptions through Paddle.com. Mybizz will also provide for clients to receive direct bank payments from their customers. Mybizz clients may choose to offer their customers "terms, 30 days on invoice, etc.

Each client instance selects its tax country once during onboarding, and the system currency follows from it. System currency is immutable and is the currency in which the client reports its taxes to authorities, etc.

Clients may trade internationally with any country served by Stripe.

The client may select on the app4 dashboard as to whether to show only the system price across all catalogs or to select a single nominated currency (eg. USD) across all catalogs or to present prices in the currency of the customers region (eg. a customer in South Africa will see a ZAR price)

All trade is managed in the clients system in system currency

Mybizz provides essential financial record keeping facilities not a full accounting solution. clients may forward their books to their accounting software/ accountants in the canonical format. Fomats supported, Xero, Wave, Quickbooks, CSV

International best practices must be preserved/ supported across all mechanisms

## Mybizz-Live: The Company Entity

* `C:\data-mybizz-mgt` — Company repository
  * `C:\data-mybizz-mgt\business` — Company-wide business documentation
    * `C:\data-mybizz-mgt\business\mybizz-live` — Company entity business folder
    * `C:\data-mybizz-mgt\business\mybizz-fda` (`mb-1-fda`) — Business project folder
    * `C:\data-mybizz-mgt\business\mybizz-subs` (`mb-2-subs`) — Business project folder
    * `C:\data-mybizz-mgt\business\mybizz-cs` (`mb-3-cs`) — Business project folder
    * `C:\data-mybizz-mgt\business\mybizz-ecom` (`mb-4-ecom`) — Business project folder
  * `C:\data-mybizz-mgt\marketing` — Company-wide marketing material collective for all business projects and the company entity
  * `C:\data-mybizz-mgt\desktop` — Developer's workspace

---

## Development Directory Structure (`C:\dev`)

Mybizz has several projects, and all projects follow the same standard format:

* `C:\dev`
  * `dev-{slug}` — The business project parent folder
    * `{slug}-app(number)` — Code repository (Application code)
      * `app1`, `app2`, `app3` (Each is a separate application)
      * Application code repository is generated by Anvil.works; scaffold is built by PDLF
    * `{slug}-deploy` — Deployment repository (the release image definition, GitHub only)
    * `{slug}-project-library` — Documentation repository
      * Contains all context files canonical to the specific business project
      * `project-library` structure is the list of standard folders in [[[pdlf:app-factory/phase-b-discover-and-define/b11-config|Step 11 Configuration]]](C:/pdlf/app-factory/phase-b-discover-and-define/b11-config.md)

### Active Project & Global Folders

* `C:\dev\dev-mb-1-fda` — Business project parent folder
* `C:\dev\dev-mb-2-subs` — Business project parent folder
* `C:\dev\dev-mb-3-cs` — Business project parent folder
* `C:\dev\dev-mb-4-ecom` — Business project parent folder
* `C:\dev\dev-m3-custom-theme` — Google Material 3 custom theme developed by Mybizz for Mybizz applications built in Anvil.works
* `C:\dev\project-library-global` — Common business project documentation repository. Contains all context files (excluding business and marketing files) relevant to all projects belonging to Mybizz. No content here relates to any specific business project.

---

## Reference Documentation & Scripts

* `C:\mybizz\mybizz-os-docs\os-reference-docs\docmap.md`
* `C:\mybizz\scripts\build-docmap.py` — Tool for building `docmap.md`
* "[[[mybizz-os-docs:os-reference-docs/mybizz-os-explainer]]](C:/mybizz/mybizz-os-docs/os-reference-docs/mybizz-os-explainer.md)"
* "[[[mybizz-os-docs:os-reference-docs/mybizz-scope-list]]](C:/mybizz/mybizz-os-docs/os-reference-docs/mybizz-scope-list.md)"
* "C:\mybizz\mybizz-os-docs\os-reference-docs\mybizz-structure.md"
* "[[[mybizz-os-docs:os-reference-docs/repo-organization]]](C:/mybizz/mybizz-os-docs/os-reference-docs/repo-organization.md)"
* "[[[mybizz-os-docs:os-reference-docs/skills-catalog]]](C:/mybizz/mybizz-os-docs/os-reference-docs/skills-catalog.md)"
* "[[[mybizz-os-docs:os-reference-docs/system-integrity-explainer]]](C:/mybizz/mybizz-os-docs/os-reference-docs/system-integrity-explainer.md)"
* "[[[mybizz-os-docs:os-reference-docs/memory-master-explainer]]](C:/mybizz/mybizz-os-docs/os-reference-docs/memory-master-explainer.md)"

### Document Management

* "C:\mybizz\scripts\commit-all.sh"
* "[[[mybizz-config-docs:mb-doc-check/doc-check-explainer]]](C:/mybizz/mybizz-config-docs/mb-doc-check/doc-check-explainer.md)"
* "C:\mybizz\scripts\mb-doc-check.py"
* "[[[mybizz-config-docs:mb-close-out/mb-close-out-explainer]]](C:/mybizz/mybizz-config-docs/mb-close-out/mb-close-out-explainer.md)"
* "[[[mybizz-config-docs:mb-project-docs/project-docs-explainer]]](C:/mybizz/mybizz-config-docs/mb-project-docs/project-docs-explainer.md)"
* "[[[mybizz-os-docs:os-reference-docs/frontmatter-conventions]]](C:/mybizz/mybizz-os-docs/os-reference-docs/frontmatter-conventions.md)"
* "[[[mybizz-os-docs:os-reference-docs/documentation-linking-explainer]]](C:/mybizz/mybizz-os-docs/os-reference-docs/documentation-linking-explainer.md)"

### PDLF System

- "[[[pdlf:pdlf-library/pdlf-explainer-docs/pdlf-testing-explainer]]](C:/pdlf/pdlf-library/pdlf-explainer-docs/pdlf-testing-explainer.md)"

- "[[[pdlf:pdlf-library/pdlf-explainer-docs/pdlf-explainer]]](C:/pdlf/pdlf-library/pdlf-explainer-docs/pdlf-explainer.md)"

## Documentations Split Definition

### Business Documentation

"C:\data-mybizz-mgt\business"

Holds business related documentation regarding Mybizz-Live and the business projects where the documentation is strictly of a business nature and is specifically not canonical to application dev work 

### Marketing Documentation

"C:\data-mybizz-mgt\marketing"

Holds marketing related documentation regarding Mybizz-Live and the business projects where the documentation is strictly of a marketing nature and is specifically not canonical to application dev work

### Application Dev Documentation

Documentation is split between the code repo and the project library repo The difference being documentation included with the code repo is such documentation that will travel with the application to anvil.works environment and forms a part of the served application. The project library repo carries all content canonical to the development of the application but which does not form a part of the developed, served application

Note that app4 is not present in the scaffold as app4 is the distributed client instance. (See: "[[[default:adr-global/adr-client-instance-readme-five-app-system]]](C:/dev/project-library-global/adr-global/adr-client-instance-readme-five-app-system.md)" & "[[[default:specifications-global/spec-five-app-architecture-model]]](C:/dev/project-library-global/specifications-global/spec-five-app-architecture-model.md)")

- "C:\dev\dev-m3-custom-theme"
  
  - "C:\dev\dev-m3-custom-theme\m3-custom-theme (Code Repo)
  
  - "C:\dev\dev-m3-custom-theme\m3-custom-theme-project-library" (Documentation repo)

- "C:\dev\dev-mb-1-fda"
  
  - "C:\dev\dev-mb-1-fda\mb-1-fda-app1" (Code Repo)
  
  - "C:\dev\dev-mb-1-fda\mb-1-fda-app2" (Code Repo)
  
  - "C:\dev\dev-mb-1-fda\mb-1-fda-app3" (Code Repo)
  
  - "C:\dev\dev-mb-1-fda\mb-1-fda-deploy" (Deployment repo)
  
  - "C:\dev\dev-mb-1-fda\mb-1-fda-project-library" (Documentation repo)

- "C:\dev\dev-mb-2-subs"
  
  - "C:\dev\dev-mb-2-subs\mb-2-subs-app1" (Code Repo)
  
  - "C:\dev\dev-mb-2-subs\mb-2-subs-app2" (Code Repo)
  
  - "C:\dev\dev-mb-2-subs\mb-2-subs-app3" (Code Repo)
  
  - "C:\dev\dev-mb-2-subs\mb-2-subs-deploy" (Deployment repo)
  
  - "C:\dev\dev-mb-2-subs\mb-2-subs-project-library" (Documentation repo)

- "C:\dev\dev-mb-3-cs"
  
  - "C:\dev\dev-mb-3-cs\mb-3-cs-app1" (Code Repo)
  
  - "C:\dev\dev-mb-3-cs\mb-3-cs-app2" (Code Repo)
  
  - "C:\dev\dev-mb-3-cs\mb-3-cs-app3" (Code Repo)
  
  - "C:\dev\dev-mb-3-cs\mb-3-cs-deploy" (Deployment repo)
  
  - "C:\dev\dev-mb-3-cs\mb-3-cs-project-library" (Documentation repo)

- "C:\dev\dev-mb-4-ecom"
  
  - "C:\dev\dev-mb-4-ecom\mb-4-ecom-app1" (Code Repo)
  
  - "C:\dev\dev-mb-4-ecom\mb-4-ecom-app2" (Code Repo)
  
  - "C:\dev\dev-mb-4-ecom\mb-4-ecom-app3" (Code Repo)
  
  - "C:\dev\dev-mb-4-ecom\mb-4-ecom-deploy" (Deployment repo)
  
  - "C:\dev\dev-mb-4-ecom\mb-4-ecom-project-library" (Documentation repo)

- "C:\dev\dev-mb-5-mgmt"
  
  - "C:\dev\dev-mb-5-mgmt\mb-5-mgmt" (Code Repo)
  
  - "C:\dev\dev-mb-5-mgmt\mb-5-mgmt-project-library" (Documentation repo)

### Global Dev Documentation

#### Project Library Global

"C:\dev\project-library-global" (See also: "[[[default:project-library-global-readme]]](C:/dev/project-library-global/project-library-global-readme.md)")

Shared standards library, referenced by every Mybizz project — global ADRs, policies,
specifications, document standards and the test suite that apply across the whole division, not to any single project.

It is a reference library that every project reads from. It depends on nothing else.

### Operating System Documentation

#### Mybizz OS Documentation

"C:\mybizz\mybizz-os-docs" (See also: "C:\mybizz\README.md")

##### Essential Reference Files:

- "C:\mybizz\mybizz-os-docs\os-reference-docs"
  
  - "[[[mybizz-os-docs:os-reference-docs/mb-close-out-copy]]](C:/mybizz/mybizz-os-docs/os-reference-docs/mb-close-out-copy.md)"
  - "[[[mybizz-os-docs:os-reference-docs/memory-master-explainer]]](C:/mybizz/mybizz-os-docs/os-reference-docs/memory-master-explainer.md)"
  - "[[[mybizz-os-docs:os-reference-docs/mybizz-os-explainer]]](C:/mybizz/mybizz-os-docs/os-reference-docs/mybizz-os-explainer.md)"
  - "[[[mybizz-os-docs:os-reference-docs/mybizz-scope-list]]](C:/mybizz/mybizz-os-docs/os-reference-docs/mybizz-scope-list.md)"
  - "C:\mybizz\mybizz-os-docs\os-reference-docs\mybizz-structure.md"
  - "[[[mybizz-os-docs:os-reference-docs/opencode-reset-management]]](C:/mybizz/mybizz-os-docs/os-reference-docs/opencode-reset-management.md)"
  - "[[[mybizz-os-docs:os-reference-docs/repo-organization]]](C:/mybizz/mybizz-os-docs/os-reference-docs/repo-organization.md)"
  - "[[[mybizz-os-docs:os-reference-docs/skills-catalog]]](C:/mybizz/mybizz-os-docs/os-reference-docs/skills-catalog.md)"
  - "[[[mybizz-os-docs:os-reference-docs/system-integrity-explainer]]](C:/mybizz/mybizz-os-docs/os-reference-docs/system-integrity-explainer.md)"
  - "[[[mybizz-os-docs:os-reference-docs/wsl-path-references]]](C:/mybizz/mybizz-os-docs/os-reference-docs/wsl-path-references.md)"
  - "[[[mybizz-os-docs:os-reference-docs/docmap]]](C:/mybizz/mybizz-os-docs/os-reference-docs/docmap.md)"
  - "[[[mybizz-os-docs:os-reference-docs/documentation-linking-explainer]]](C:/mybizz/mybizz-os-docs/os-reference-docs/documentation-linking-explainer.md)"
  - "[[[mybizz-os-docs:os-reference-docs/frontmatter-conventions]]](C:/mybizz/mybizz-os-docs/os-reference-docs/frontmatter-conventions.md)"

- "C:\mybizz\mybizz-os-docs\operating-procedures"

- "C:\mybizz\mybizz-os-docs\os-decisions"

#### Mybizz Config Documentation

"C:\mybizz\mybizz-config-docs" (See Also: "[[[mybizz-config-docs:mybizz-config-docs-readme]]](C:/mybizz/mybizz-config-docs/mybizz-config-docs-readme.md)")

Tool-by-tool configuration reference documents — one folder per tool, each holding a single,
purely functional reference: what's installed, where, how it's configured, and how to verify
it's working. Not historical narrative, not task-completion reports — this suite is
steady-state functional reference only.

#### PDLF Documentation

"C:\pdlf" (see also: "[[[pdlf:pdlf-readme]]](C:/pdlf/pdlf-readme.md)" &  "[[[pdlf:pdlf-library/pdlf-explainer-docs/pdlf-explainer]]](C:/pdlf/pdlf-library/pdlf-explainer-docs/pdlf-explainer.md)")

PDLF (Project Development Lifecycle Framework) is an implemented system, not a project. It builds Anvil applications. The developer chooses an application and starts PDLF's orchestrator in a Claude Code session in the project's workspace; the orchestrator then runs the steps of the run in order, from the application's definition to its release. The applications PDLF builds are the projects. PDLF itself has no code repository.

PDLF draws its knowledge and standards, Anvil knowledge included, from `project-library-global`, a separate and permanent repository. This repository holds only how PDLF itself works.

## Links

- **Uses:** [[[mybizz-os-docs:os-reference-docs/docmap]]](C:/mybizz/mybizz-os-docs/os-reference-docs/docmap.md) (folder map); [[[mybizz-os-docs:os-reference-docs/mybizz-os-explainer]]](C:/mybizz/mybizz-os-docs/os-reference-docs/mybizz-os-explainer.md) (what Mybizz-OS is); [[[mybizz-os-docs:os-reference-docs/documentation-linking-explainer]]](C:/mybizz/mybizz-os-docs/os-reference-docs/documentation-linking-explainer.md) (linking); [[[mybizz-os-docs:os-reference-docs/frontmatter-conventions]]](C:/mybizz/mybizz-os-docs/os-reference-docs/frontmatter-conventions.md) (frontmatter); [[[mybizz-os-docs:os-reference-docs/memory-master-explainer]]](C:/mybizz/mybizz-os-docs/os-reference-docs/memory-master-explainer.md) (memory); [[[mybizz-os-docs:os-reference-docs/mybizz-scope-list]]](C:/mybizz/mybizz-os-docs/os-reference-docs/mybizz-scope-list.md) (scope); [[[default:adr-global/adr-client-instance-readme-five-app-system]]](C:/dev/project-library-global/adr-global/adr-client-instance-readme-five-app-system.md) (the five apps).
- **Topics:** documents; business.
