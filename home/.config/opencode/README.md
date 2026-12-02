# OpenCode configuration

`opencode.jsonc` references provider credentials with `{file:...}` so that API keys are not stored in this repository.

For each provider, place its key without a trailing newline at:

```text
~/.config/opencode/secrets/<provider-id>.key
```

Keep the secrets directory private:

```bash
chmod 700 ~/.config/opencode/secrets
chmod 600 ~/.config/opencode/secrets/*.key
```

The secret files are intentionally local and are not part of this backup. Restore them separately from a private credential store when setting up a new machine. The combined provider remains `lanparty`; the group-specific providers use the `gpt-load-*` IDs.
