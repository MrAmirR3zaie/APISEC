# Contributing

Contributions that improve technical accuracy, source preservation, security guidance, testing procedures, diagrams, or documentation usability are welcome.

## Before Submitting

- Treat [the production deployment manual](docs/production-deployment-manual.md) as the canonical source.
- Do not silently rewrite source terminology or remove warnings and limitations.
- Clearly distinguish original source material from new explanatory or verified context.
- Add external references only when they are known and authoritative.
- Do not include real secrets, private keys, certificates, credentials, customer data, or production host information.
- Do not claim penetration-test findings or OWASP compliance without evidence.
- Keep offensive examples limited to isolated, authorized environments.

## Documentation Changes

- Use consistent heading hierarchy and relative Markdown links.
- Keep Mermaid diagrams GitHub-compatible.
- Verify shell commands for the stated operating system.
- For macOS package guidance, prefer verified MacPorts package names and `sudo port install`.
- Do not introduce Homebrew as the primary installation method.
- Avoid fabricated screenshots, metrics, or test results.

## Validation

Before opening a pull request:

```bash
git diff --check
grep -RInE '[[:blank:]]+$' --include='*.md' .
```

Validate internal links and Mermaid diagrams with repository-appropriate tooling. Security or configuration changes should include a focused test plan and rollback considerations.
