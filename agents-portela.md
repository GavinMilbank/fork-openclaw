# Agent Guide - Shared for Portela

## Build, Test, and Development Commands
- install `scripts/install.macos.sh`
- set env for any work `source ./env.sh`
- agents test `command.sh` with `source env.sh && command.sh`

## Code Style

### General Principles
- **Fail fast**: Let exceptions propagate rather than catching them. No defensive exception handling.
- **Vertical compactness**: Minimize vertical whitespace. Compress code while maintaining readability.
- **Brevity**: Use terse, compact code. Avoid unnecessary verbosity.
- **Comments**: Only add when explicitly requested or for genuinely complex logic.

### File Organization
- Keep related functions together.
- Group imports/requires at the top.
- Place configuration/environment variables at the very beginning.

### Python
- Build file paths with f-strings: `f"{DATA_DIR}/input/{name}.csv"`, not `os.path.join()`.
- Use type hints for function signatures and descriptive variable names.
- Prefer f-strings for formatting (logging, messages, paths).
- Read configuration from environment variables at top of files: `os.environ["VAR_NAME"]`.
- No try/except blocks unless absolutely necessary - let failures propagate.
- Minimize blank lines between functions and logical blocks.

### JavaScript / TypeScript
- Use `const`/`let`, never `var`.
- Use arrow functions and descriptive naming.
- Follow the same fail-fast principle - minimal error handling.

### R
- Use descriptive variable names.
- Follow tidyverse conventions where applicable.

## Coding Guidelines
1. **Functional First**: Prefer pure functions and immutability.
2. **Error Handling**: Use `Result` patterns (Success/Failure objects) instead of throwing naked errors.
3. **Component Structure**: Keep components under 150 lines. Extract into `/hooks` or sub-components if larger.
4. **Naming**: PascalCase for components, camelCase for variables/functions, kebab-case for files.

## Rules of Engagement
- **DO NOT** modify `.env` files without explicit permission.
- **DO NOT** install new packages unless specifically asked.
- **ALWAYS** run the type-checker after refactoring a shared interface.
- **ALWAYS** provide a brief "Summary of Changes" in terminal output.

## AI Agent Notes
- **Gemini**: Use long-context window to analyze entire dependency graph before suggesting changes. Prioritize type-safety and Google-style documentation.
- **Claude**: Stay concise. Follow the Rule of Least Power. Prefer simple scripts over complex libraries.
- **Codex**: Authorized to run `npm test` and `git diff` autonomously to verify work before reporting completion.
