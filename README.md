# kneepad-action

GitHub Action for [kneepad](https://github.com/workupsandy/kneepad): block or snapshot destructive commands in CI with a 253-rule footgun database.

Kneepad is a local guardrail for AI coding agents. It checks shell commands before they run, blocks the most destructive, snapshots files before risky ones, and writes a tamper-evident audit log. This action runs `kneepad check` in CI and fails the job when kneepad denies the command.

## Usage

```yaml
- uses: workupsandy/kneepad-action@v1
  with:
    command: rm -rf build/
```

Fail also when kneepad asks for confirmation:

```yaml
- uses: workupsandy/kneepad-action@v1
  with:
    command: git push --force origin main
    fail-on-ask: 'true'
```

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `command` | yes | | Shell command to check with kneepad before it runs. |
| `version` | no | `0.3.11` | kneepad version to install from PyPI. |
| `fail-on-ask` | no | `false` | Also fail on kneepad exit 10 (ask), not only exit 20 (deny). |

## Notes

- The command is passed through an environment variable, not interpolated into the shell script.
- Kneepad itself is stdlib-only Python for Linux, macOS and Windows. See https://github.com/workupsandy/kneepad for hooks for Claude Code, Codex, Cursor, Copilot and Windsurf.

## Licence

MIT
