<p align="center">
  <img src="assets/images/tabiora-header.png" alt="Tabiora" width="640">
</p>

Tabiora is a planned restaurant platform that helps customers choose a restaurant, reserve a table, pre-order dishes, request waiter assistance, and pay by phone.

**Status: Design and documentation.** Application and integration implementation are pending.

<h2 align="center">Capabilities and architecture</h2>

Release 1 covers discovery, menus, availability, table reservations, pre-orders without mandatory online payment and basic notifications. Release 2 adds prepayment, in-restaurant bill payment and waiter assistance (Q-12/Q-13). Restaurant employees use one Manager type with explicit restaurant-scoped permissions. The [functional requirements](docs/requirements/functional-requirements.md#must-have) define release priorities. The [overview](docs/overview.md#roles-and-responsibilities) covers users and the proposed pilot.

The pilot proposes one modular backend for the Customer App and Staff Interface. It uses logical ports for booking authority, payment verification, restaurant handoff, and staff notifications. See the [Architecture Map](docs/architecture/architecture-map.md).

<h2 align="center">Documentation</h2>

| Document | Content |
| --- | --- |
| **[Final Software Architecture Document](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit)** | Complete academic architecture report |
| [Project overview](docs/overview.md) | Problem, stakeholders, scope and pilot assumptions |
| [Project context](docs/requirements/Context.md) | Business goals, boundaries and constraints |
| [Project description and mock records](docs/requirements/project-evidence.md) | Original brief and elicitation evidence |
| [Elicitation answers](docs/requirements/Requirements%20Elicitation.md) | Complete question and answer register |
| [Canonical requirements catalogue](docs/requirements/Requirements.md) | FR, NFR, AC, priorities and acceptance criteria |
| [Functional requirements](docs/requirements/functional-requirements.md) | Release scope, lifecycles and permissions |
| [Non-functional requirements](docs/requirements/non-functional-requirements.md) | Quality targets and verification |
| [Quality scenarios](docs/requirements/Quality%20Attributes.md) | Measurement boundaries and test conditions |
| [Architectural constraints](docs/requirements/architectural-constraints.md) | Mandatory constraints and integration recommendations |
| [Open stakeholder questions](docs/requirements/open-questions.md) | Decisions, proposals and unresolved dependencies |
| [Use cases](docs/requirements/use-cases.md) | Actor diagrams and UC-01–UC-08 |
| [Architecture and UML](docs/architecture/README.md) | Architecture baseline, diagrams, ADRs and deployment |
| [Requirement-level traceability](docs/requirements/requirement-traceability.md) | Elicitation, requirements, design and verification |
| [ASR traceability](docs/requirements/ASR-Traceability%20Matrix.md) | Architecture drivers, tests and risks |
| [Risk register](docs/requirements/Risk%20Register.md) | Mitigation, monitoring and remaining risks |
| [Development approach](docs/development/methodology.md) | Sprint plan and prototype validation |
| [Verification plan](docs/development/implementation-testing.md) | Planned acceptance, integration and recovery tests |
| [Delivery and maintenance](docs/development/delivery-and-maintenance.md) | Milestones, ownership and maintenance |
| [Diagram source guide](assets/diagrams/README.md) | Editable UML sources, PNG exports and rendering |

<h2 align="center">Laboratory materials</h2>

The documentation table above indexes the coursework, with editable models and rendered diagrams in the diagram source guide.

<h2 align="center">Repository structure</h2>

```text
docs/
  overview.md                 Project context and boundaries
  requirements/               Baseline, acceptance checks, use cases, decisions
  architecture/               Baseline, map, ADRs, deployment, and UML
  development/                Planned lifecycle and methodology
assets/
  images/                     README images
  diagrams/                   One folder per diagram, with an editable source and PNG
```
