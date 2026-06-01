# CLAUDE.md

This file provides guidance to AI assistants (Claude Code and others) working in this repository.

## Repository Status

This repository is currently **empty** — no source files, build system, or dependencies have been committed yet. This CLAUDE.md is the first file in the project and serves as a living document to be updated as the codebase grows.

## Getting Started

When adding the first meaningful files to this project, update this document to cover:

- **Project purpose** — what the project does and who uses it
- **Tech stack** — languages, frameworks, and runtime versions
- **Directory layout** — where source, tests, config, and assets live
- **Development setup** — how to install dependencies and run the project locally
- **Test commands** — how to run the test suite and linters
- **Build/deploy** — how to build for production and deploy

## Development Conventions

### Branching

- Feature branches follow the pattern `claude/<short-description>-<id>`
- Commit directly to the designated feature branch; never push to `main` without a PR

### Commit Messages

- Use imperative mood: `Add feature`, `Fix bug`, `Update docs`
- Keep the subject line under 72 characters
- Focus on the *why* rather than the *what*

### Code Style

- Conventions will be defined here once a language/framework is chosen
- Prefer linting/formatting tools configured in the repo (e.g., ESLint, Prettier, Ruff, gofmt) over manual style enforcement

### Security

- Never commit secrets, credentials, API keys, or `.env` files
- Use environment variables or a secrets manager for sensitive values
- Validate all user input at system boundaries

## AI Assistant Instructions

- **Read this file first** before making any changes
- **Prefer editing existing files** over creating new ones
- **Do not add comments** unless the reason is genuinely non-obvious
- **Match the existing style** of whatever code is already present
- **Ask before large refactors** — confirm scope with the user before restructuring the codebase
- **Update this file** whenever a meaningful new convention, tool, or structure is introduced

## Repository Metadata

- **Owner:** jorgecidade11-cloud
- **Remote:** `jorgecidade11-cloud/jorge`
- **Primary branch:** `main`
