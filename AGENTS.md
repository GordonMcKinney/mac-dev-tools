# Agent instructions

## Documentation

- Keep `README.md`'s tool list aligned with the tools in the current working tree.
- When adding, removing, or renaming a tool, update the README in the same change.
- Update its description when behavior, dependencies, or side effects change.
- Keep every README line at 100 characters or fewer.
- Document notable platform assumptions, external services, credentials, and
  destructive or persistent behavior.
- Keep each tool's `--help` text consistent with its actual behavior.

## Safety and portability

- Treat the working tree as user-owned; inspect changes before editing.
- Never inspect Git history for a current-content review unless asked.
- Do not run network-facing, destructive, or persistent tools during review.
  Use mocks and temporary directories for tests.
- Quote arguments, validate external input, and do not use `eval` on user input.
- Prefer hidden prompts or stdin for secrets instead of command-line arguments.
- Check external dependencies and provide actionable errors; make optional
  integrations optional in practice.
- Use a shebang that matches the shell features used. Avoid unnecessary
  machine-specific paths, accounts, or organization-specific defaults.
- Make irreversible effects, data deletion, credential storage, and generated
  files containing secrets clear in help text and documentation.

## Review and tests

- Review current files only unless the task explicitly includes history.
- Never print secret values in review output; identify their location and type.
- For binaries, document known platform and architecture, and state audit limits.
- Run the relevant shell syntax checks and safe mocked tests after script changes.
- Do not stage, commit, or push unless explicitly requested.
