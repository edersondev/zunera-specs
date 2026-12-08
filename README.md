# Zunera specifications

Product requirements, API contracts, implementation plans, and design guidance for Zunera, a personal finance application. Application code lives in the sibling [`zunera-backend`](https://github.com/edersondev/zunera-backend) and [`zunera-frontend`](https://github.com/edersondev/zunera-frontend) repositories.

## Find a feature

Each numbered directory under [`specs/`](specs/) describes one feature. Start with `spec.md` for user needs and acceptance criteria, `plan.md` for implementation design, and `tasks.md` for delivery steps. Where relevant, `contracts/` holds API definitions and `quickstart.md` holds verification journeys.

The current Spec Kit feature directory is recorded in [`.specify/feature.json`](.specify/feature.json). Project-wide rules live in the [constitution](.specify/memory/constitution.md) and [AGENTS.md](AGENTS.md).

## Design guidance

Frontend work follows the [design foundation](docs/design/design-foundation.md), [app shell](docs/design/app-shell.md), [navigation](docs/design/navigation.md), and [components](docs/design/components.md) documents.

## Delivery workflow

Specify and plan each feature here. Define and test the backend API contract, authorization, and validation before frontend implementation. Keep the same feature branch name in this repository and every application repository affected by the feature. Run tests and style checks in the application repositories; their READMEs contain setup and verification commands.

The only npm dependency here is Redocly CLI for working with OpenAPI contracts. Install it with `npm ci` when needed; this repository has no application build or test script.
