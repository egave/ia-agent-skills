# IA Agent Skills

A curated repository of specialized skills designed to empower AI agents with advanced capabilities in software development, technical writing, and agile project management.

## Repo Metadata

- **Author**: egave
- **Repository**: [https://github.com/egave/ia-agent-skills.git](https://github.com/egave/ia-agent-skills.git)

## Table of Contents

- [Overview](#overview)
- [Key Skills](#key-skills)
- [Project Structure](#project-structure)
- [Installation and Usage](#installation-and-usage)
- [Key Project Documentation](#key-project-documentation)

## Overview

This project serves as a centralized hub for AI agent "skills"—structured sets of instructions, templates, and resources that can be loaded into an AI assistant to perform specific high-level tasks. These skills ensure consistency, quality, and adherence to best practices across various domains of technical work.

## Key Skills

### 🎨 Design & Strategy

| Skill | Description |
| --- | --- |
| **Brainstorming** | Transforms vague ideas into validated designs through disciplined reasoning and collaboration. |
| **Multi-Agent Brainstorming** | Structured peer-review process using multiple specialized agents to validate designs and surface risks. |
| **User Story Writing** | Guides the creation of effective user stories using INVEST principles and Gherkin. |

### ⚛️ Frontend Engineering

| Skill | Description |
| --- | --- |
| **Frontend Developer** | Expert in React 19, Next.js 15, and modern architecture with focus on performance and RSC. |
| **Frontend Design** | Creative engineering for distinctive, high-craft, and production-grade user interfaces. |
| **Frontend Dev Guidelines** | Strict architectural standards and performance-safe defaults for scalable React applications. |
| **Frontend API Integration** | Production-ready patterns for resilient API communication, race-safe state, and error handling. |

### 🛠️ Code Quality & Refactoring

| Skill | Description |
| --- | --- |
| **Code Reviewer** | High-precision reviews for bugs, security vulnerabilities, and adherence to project conventions. |
| **Refactoring: Clean Code** | Improving code quality, maintainability, and performance using SOLID and clean code principles. |
| **Refactoring: Tech Debt** | Identifying, quantifying, and prioritizing technical debt with actionable remediation plans. |
| **Code Simplifier** | Enhancing code clarity, consistency, and elegance while preserving exact functionality. |

### 💾 Backend & Specialized Engineering

| Skill | Description |
| --- | --- |
| **NoSQL Expert** | Design patterns for distributed wide-column and ordered KV stores (DynamoDB, DenoKV, Cassandra). |
| **Telegram grammY Developer** | Expert implementation of Telegram Bots using the grammY framework and TypeScript. |
| **Docs Architect** | Architecture for comprehensive technical documentation, long-form manuals, and books. |

### 📝 Documentation & Management

| Skill | Description |
| --- | --- |
| **Project Documentation** | Centralized management of repository-level documentation (README, TODO, DESIGN). |
| **Documentation Workflow** | Comprehensive workflow for API docs, architecture diagrams, and user guides. |
| **Documentation Templates** | Standard structures and AI-friendly guidelines for all documentation types. |
| **Technical Writer** | High-quality technical content, tutorials, and clear explanations of complex concepts. |

## Project Structure

```text
IA-Agent-Skills/
└── skills/
    ├── brainstorming/
    ├── code-refactoring-refactor-clean/
    ├── code-refactoring-tech-debt/
    ├── code-reviewer/
    ├── code-simplifier/
    ├── docs-architect/
    ├── documentation/
    ├── documentation-templates/
    ├── frontend-api-integration-patterns/
    ├── frontend-design/
    ├── frontend-dev-guidelines/
    ├── frontend-developer/
    ├── multi-agent-brainstorming/
    ├── nosql-expert/
    ├── project-documentation/
    ├── technical-writer/
    ├── telegram-grammyjs-developper/
    └── user-story-writing/
```

## Installation and Usage

### Prerequisites

- A compatible AI Agent environment (e.g., Gemini-based coding assistants).
- Basic knowledge of Markdown and specialized domains (grammY, Agile, etc.).

### Loading a Skill

To use a skill, point your AI assistant to the specific `SKILL.md` file within the `skills/` directory.

Example:
> "Using the instructions in `skills/project-documentation/SKILL.md`, please update the project documentation."

## Key Project Documentation

| Document | Description |
| --- | --- |
| [README.md](README.md) | This file - the developer front door |

## Useful Commands

As this is a resource repository, there are no execution scripts in the root. Each skill contains its own specific instructions and reference materials.

| Command | Description |
| --- | --- |
| `ls skills/` | List all available skills in the repository |
| `cat skills/[skill-name]/SKILL.md` | Read the instructions for a specific skill |
