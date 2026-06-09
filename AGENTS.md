# AGENTS.md

Guidance for AI agents working in this repository.

## Repository status

This repository currently contains only `README.md` (`# Marketingtool`). There is no application source code, dependency manifests, Docker configuration, CI workflows, or test suites yet.

## Cursor Cloud specific instructions

### Services

No services need to be started. There is no dev server, API, database, or background worker defined in the repository.

### Dependency refresh

The VM update script is a no-op (`true`) because there are no project dependencies to install. After application code is added (for example `package.json`, `requirements.txt`, or `docker-compose.yml`), update the VM update script accordingly.

### Lint / test / build / run

These commands are not applicable until a stack is chosen and committed. When code is added, document the standard commands here and in `README.md` rather than duplicating them in multiple places.

### VM toolchain

The cloud VM provides Node.js (v22), npm, Python 3.12, and git. Docker is not installed on the VM by default.

### Getting started (once code exists)

1. Add the chosen stack and dependency files to the repository.
2. Update the VM update script with the install command for that stack.
3. Add run/lint/test instructions to `README.md` and this file.
