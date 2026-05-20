# Contributing

Contributions are welcome if they keep this repository clean, importable, and safe for n8n users.

## Workflow Rules

- Use one workflow per JSON file.
- Use the naming pattern `agent__*.json`, `workflow__*.json`, or `tool__*.json`.
- Keep file names lowercase, descriptive, and hyphen-separated.
- Validate JSON before opening a pull request:

```bash
jq empty *.json
```

- Do not commit credentials, tokens, webhook secrets, customer data, execution logs, or private URLs.
- Add a short README catalog entry for every new workflow.
- Prefer reusable sub-workflows for common tasks.

## Pull Request Checklist

- [ ] JSON is valid.
- [ ] Workflow imports into n8n.
- [ ] Credentials and secrets are removed.
- [ ] README catalog is updated.
- [ ] Risky production actions are documented.
