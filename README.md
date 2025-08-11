# ADR-driven Development with Cursor

This repository demonstrates how to use Architecture Decision Records (ADRs) to guide development and ensure code compliance with established architectural decisions. It showcases a Tekton task that has been built following multiple Konflux ADRs.

## What's Included

- **Architecture submodule**: Contains the complete set of Konflux ADRs
- **Example Tekton task**: A "Hello World" task that demonstrates compliance with multiple ADRs
- **Cursor integration**: Workspace rules that help Cursor understand and enforce ADR compliance

## Getting Started

1. **Clone the repository**:
   ```bash
   git clone https://github.com/twaugh/adr-driven.git
   cd adr-driven
   ```

2. **Initialize the architecture submodule**:
   ```bash
   git submodule update --init
   ```

3. **(Optional) Use sparse checkout for ADRs only**:
   ```bash
   cd architecture
   git sparse-checkout set ADR
   cd ..
   ```

Now you can explore the ADRs and see how they've influenced the example code.

## Project Structure

```
adr-driven/
├── .cursor/
│   └── rules/
│       └── adr-enforcement.mdc  # Cursor rules file for ADR enforcement
├── architecture/              # Submodule containing Konflux ADRs
│   ├── ADR/                  # Architecture Decision Records
│   │   ├── 0000-adr-template.md
│   │   ├── 0001-pipeline-service-phase-1.md
│   │   ├── 0006-log-conventions.md
│   │   ├── 0025-appstudio-pipeline-serviceaccount.md
│   │   ├── 0030-tekton-results-naming-convention.md
│   │   ├── 0046-common-task-runner-image.md
│   │   └── ... (40+ ADRs total)
│   └── README.md             # Architecture documentation
├── hello-world-task.yaml     # Example Tekton task following ADRs
├── .gitmodules               # Submodule configuration
└── README.md                 # This file
```

## Example: ADR-Compliant Tekton Task

The `hello-world-task.yaml` demonstrates how multiple ADRs influence real code:

- **ADR-0006**: Structured JSON logging with required fields
- **ADR-0025**: Uses appstudio-pipeline ServiceAccount
- **ADR-0030**: Follows Tekton results naming conventions
- **ADR-0046**: Uses common task runner image (UBI9)
- **ADR-0014**: Designed to let pipelines proceed (no blocking failures)

## How Cursor Helps

The `.cursor/rules/adr-enforcement.mdc` file is the key to making this repository ADR-aware. This Cursor rules file:

- **Enforces ADR compliance**: Automatically guides code suggestions to follow established architectural decisions
- **References the ADR directory**: Points Cursor to the `architecture/ADR/` directory for architectural guidance
- **Covers key areas**: Logging standards, naming conventions, security patterns, pipeline behavior, and more
- **Provides contextual help**: Suggests implementations that align with specific ADRs during development

### What the Rules File Does

The ADR enforcement rules help with:
- **Service Architecture**: Ensuring proper decoupling and service boundaries
- **Logging Standards**: Following structured logging with required fields (ADR-0006)
- **Security & Permissions**: Implementing proper RBAC and secret management
- **Pipeline Standards**: Following "Let Pipelines Proceed" principles (ADR-0014)
- **Naming Conventions**: Using consistent parameter and resource naming
- **API Design**: Applying "convention over configuration" principles

This creates a development environment where architectural decisions are actively enforced during coding, making it easier to maintain consistency across the codebase and ensuring new code follows established patterns.
