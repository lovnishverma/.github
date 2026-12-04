# Contributing Guidelines

Thank you for your interest in contributing! Whether you are reporting a bug, proposing a feature, improving documentation, or submitting code, your contributions are genuinely appreciated.

By participating in any repository under `@lovnishverma`, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).

---

## Ways to Contribute

- **Report Bugs:** File clear, reproducible bug reports using the repository's issue templates.
- **Suggest Enhancements:** Propose new features or workflow improvements with a clear use case.
- **Improve Documentation:** Fix typos, clarify setup instructions, or add usage examples.
- **Submit Code & Tests:** Pick up open issues, fix bugs, optimize performance, or expand test coverage.

---

## Development Workflow

### 1. Fork & Clone

1. Fork the target repository on GitHub and clone your fork locally:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
2. Add the original repository as `upstream` so you can sync future updates:
   ```bash
   git remote add upstream https://github.com/lovnishverma/<repo-name>.git
   ```

### 2. Sync & Create a Branch

Keep your local `main` branch current and create a descriptive feature or fix branch:

```bash
git checkout main
git pull upstream main
git checkout -b feat/your-feature-name
```

Recommended branch prefixes: `feat/`, `fix/`, `docs/`, `refactor/`, `perf/`, `test/`, `chore/`.

### 3. Implement & Verify

- Keep changes focused on a single issue or logical improvement.
- Add or update unit/integration tests for behavioral changes.
- Update relevant documentation (`README.md`, docstrings, configuration examples) when behavior or public APIs change.
- Run the repository's test suite, linter, and formatter locally before committing.
- Never commit secrets, API keys, `.env` files, large binary artifacts, or unrelated editor configs.

### 4. Commit Using Conventional Commits

We follow [Conventional Commits](https://www.conventionalcommits.org/) for clean, readable project history:

```bash
git commit -m "feat: add validation for configuration schema"
```

Common types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`.

### 5. Open a Pull Request

Push your branch to your fork and open a Pull Request against `main`:

```bash
git push origin feat/your-feature-name
```

- Complete the Pull Request template with a clear summary, test verification, and linked issues (`Closes #123`, `Fixes #456`).
- Open a **Draft PR** early if you would like architectural feedback before finishing.
- Respond constructively during code review and avoid force-pushing after review has started unless requested.

---

## Code Style & Quality Standards

- **Match Project Conventions:** Follow the formatting, architecture, and naming conventions already established in the repository.
- **Python:** Follow [PEP 8](https://peps.python.org/pep-0008/), prefer type hints for public functions, and run configured tools (such as `ruff`, `black`, or `pytest`) when present. For Jupyter notebooks (`.ipynb`), clear transient cell outputs unless outputs are intentionally documented.
- **JavaScript / TypeScript:** Follow the project's ESLint/Prettier setup if configured, and remove temporary `console.log` or `debugger` statements.
- **Documentation:** Keep Markdown clean, verify relative links and commands, and test code snippets.

---

## Reporting Bugs & Requesting Features

1. Search existing issues and discussions first to avoid duplicates.
2. Use the issue templates in `.github/ISSUE_TEMPLATE/` (or `ISSUE_TEMPLATE/`) and include reproduction steps, expected vs. actual behavior, logs, and environment details.
3. **Security Vulnerabilities:** Do **not** open a public issue or PR. Follow our [Security Policy](SECURITY.md) for private disclosure.

---

## Licensing & Help

- All contributions are licensed under the respective repository's `LICENSE` file.
- For general questions, usage help, or design discussions, use **GitHub Discussions** (where enabled) or check the repository's `README.md`.

Thank you for helping make these projects better!
