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

| Skill | Description |
| --- | --- |
| **Project Documentation** | Automates the creation and maintenance of professional project docs (README, Architecture, Testing). |
| **Technical Writer** | Provides principles and templates for clear, user-centric developer documentation. |
| **Telegram grammY Developer** | Expert-level coding for Telegram Bots and Mini Apps using the grammY framework and TypeScript. |
| **User Story Writing** | Guides the creation of effective user stories following INVEST principles and Gherkin syntax. |

## Project Structure

```text
IA-Agent-Skills/
└── skills/
    ├── project-documentation/   # Skill for managing repository documentation
    ├── technical-writer/        # Skill for high-quality technical content
    ├── telegram-grammyjs-developer/ # Skill for Telegram bot development
    └── user-story-writing/      # Skill for agile requirement engineering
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
