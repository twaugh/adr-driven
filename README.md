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

## Setting Up ADR-Driven Development in Your Own Repository

You can set up this ADR-driven development approach in your own repository by following these steps:

### 1. Add Your ADRs to the Repository

You have several options for including ADRs in your project:

**Option A: Add as a submodule** (if ADRs are in a separate repository):
```bash
# Add your architecture repository as a submodule with shallow clone
git submodule add --depth 1 https://github.com/your-org/architecture architecture

# Initialize and update the submodule
git submodule update --init
```

**Option B: Create ADRs directly in your repository**:
```bash
# Create a directory for your ADRs
mkdir -p docs/adr  # or any structure that works for your project
```

### 2. Create the Cursor Rules File

Create the directory structure and rules file:

```bash
mkdir -p .cursor/rules
```

Then create `.cursor/rules/adr-enforcement.mdc` with content that enforces your ADRs. The rules file should include:

#### **Essential Components:**
- **YAML front matter** with description and `applies_to` patterns
- **ADR compliance section** that points Cursor to your ADR directory location
- **Reference to consult ADRs** for specific architectural guidance
- **Implementation guidelines** for how to follow and reference ADRs in code

The rules file acts as a bridge between Cursor and your ADRs - it tells Cursor where to find the architectural decisions and how to enforce them, but the actual guidelines live in the ADRs themselves.

**See [`.cursor/rules/adr-enforcement.mdc`](.cursor/rules/adr-enforcement.mdc) in this repository for a complete example** that you can adapt for your project.

### 3. Customize for Your Project

1. **Update the ADR directory path**: Change references from `architecture/ADR/` to match your ADR location (e.g., `docs/adr/`, `decisions/`, etc.)
2. **Focus on relevant ADRs**: Emphasize the architectural areas most important to your domain
3. **Add project-specific guidance**: Include any additional patterns specific to your use case
4. **Adjust scope**: Modify `applies_to` patterns if you want to limit enforcement to specific file types

### 4. Commit and Share

```bash
git add .cursor/
# Add your ADR directory (adjust path as needed)
# For submodule: git add architecture/ .gitmodules
# For direct ADRs: git add docs/adr/ (or whatever path you chose)
git commit -m "Add ADR-driven development setup with Cursor integration"
```

### Benefits

Once set up, your development environment will:
- **Automatically enforce architectural decisions** during coding
- **Provide contextual suggestions** that align with your ADRs
- **Help maintain consistency** across your codebase
- **Guide new team members** to follow established patterns
- **Prevent architectural drift** by catching deviations early

The ADR enforcement becomes an active part of your development workflow, making architectural compliance natural rather than an afterthought.
