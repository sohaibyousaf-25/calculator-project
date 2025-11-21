<!--
---
Sync Impact Report
---
- Version change: 1.0.0 → 1.0.1
- List of modified principles:
  - Modern Python with Type Hints (refined)
  - Clean and Readable Code (expanded with new quality standards)
- Added sections: None
- Removed sections: None
- Templates requiring updates:
  - ✅ .specify/templates/plan-template.md
  - ✅ .specify/templates/spec-template.md
  - ✅ .specify/templates/tasks-template.md
- Follow-up TODOs: None
-->
# calculator-project Constitution

## Core Principles

### I. Test-Driven Development
TDD is mandatory: Tests are written first, reviewed and approved by the user, and must fail before implementation begins. The Red-Green-Refactor cycle is strictly enforced.

### II. Modern Python with Type Hints
All code must be written in Python 3.12+. Explicit type hints are mandatory for all function parameters and return types, and strongly encouraged for variables, to ensure enhanced code clarity, maintainability, and static analysis capabilities. (e.g., `def add(a: float, b: float) -> float:`)

### III. Clean and Readable Code
Code must be easily understood by other developers. This mandates adherence to consistent style guides, the use of meaningful names, and keeping functions short and focused. Additionally, all functions must include clear docstrings explaining their purpose. PEP 8 naming conventions (e.g., `lowercase_with_underscores` for functions) must be followed. Lines should not exceed 100 characters. "Magic numbers" are prohibited; all numerical constants must be defined as named constants (e.g., `if x > MAX_POWER_EXPONENT:` instead of `if x > 10:`).

### IV. Architectural Decision Records (ADRs)
All significant architectural decisions must be documented in ADRs to provide context and reasoning for future development.

### V. Essential OOP Principles
Code should adhere to fundamental object-oriented principles, including SOLID, Don't Repeat Yourself (DRY), and Keep It Simple, Stupid (KISS).

## Technical Stack

The following technologies are approved for use in this project:
- **Programming Language**: Python 3.12+
- **Package Manager**: UV
- **Testing Framework**: pytest
- **Version Control**: Git

## Quality Requirements

The following quality gates must be met for all code:
- All tests must pass before merging.
- Code coverage must be at least 80%.
- Dataclasses should be used for data structures.

## Governance

This constitution supersedes all other practices. Amendments require documentation, approval, and a migration plan. All pull requests and reviews must verify compliance with these principles.

**Version**: 1.0.1 | **Ratified**: 2025-11-21 | **Last Amended**: 2025-11-21