# Contributing to Herrcht

Thank you for your interest in contributing to the **Herrcht** ecosystem! These guidelines apply across all active repositories in the organization.

Before participating, please make sure to read the `CODE_OF_CONDUCT.md` file in the repository you are contributing to.

---

## 1. Roadmap Alignment & Discussions

All contributions must be aligned with the official project roadmap:

- **Roadmap (GitHub Projects):** [https://github.com/orgs/herrcht/projects/2](https://github.com/orgs/herrcht/projects/2)

If you want to propose a change that is not on the roadmap, or if you disagree with a planned direction or technical decision, please start a thread in our centralized discussions hub before opening a Pull Request:

- **Discussions:** [https://github.com/herrcht/herrcht-launcher-web/discussions](https://github.com/herrcht/herrcht-launcher-web/discussions)

Pull requests introducing unapproved scope changes may be closed until the idea is discussed and accepted.

---

## 2. Git Workflow & Branching Strategy

We follow a strict branching and release model across repositories:

- **`main` (Stable):** Represents the latest stable code. It receives changes via **rebase from `develop`**. Do **not** open Pull Requests directly against `main`.
- **`develop` (Integration):** All Pull Requests must target `develop`.
- **`feature/**` (New Work):** When implementing a new feature or task, create a branch prefixed with `feature/` from `develop` (e.g., `feature/server-list-filter`).
- **Release Branches (`0.{MINOR}.x`):** Releases are cut from `main`. First, create a release branch named `0.{MINOR}.x` (e.g., `0.5.x`), and issue version tags (`v0.5.0`, `v0.5.1`, etc.) from that branch. Patch fixes and version bumps for that minor line are applied directly on its `0.{MINOR}.x` branch.

### Typical Feature Flow

1. Sync your local `develop` branch with `origin/develop`.
2. Create a new branch: `git checkout -b feature/<short-description>`.
3. Implement your changes, keeping commits clean and focused (Conventional Commits in English are recommended).
4. Write or update tests as appropriate.
5. Open a Pull Request targeting **`develop`**.

---

## 3. Code Quality, Testing & Security

- **Language:** All code comments, commit messages, documentation, and Pull Request descriptions must be written in **English**.
- **Testing & Coverage:** Whenever applicable, include a well-structured test suite that provides high coverage for the code you introduce or modify.
- **Security:** Never commit secrets, tokens, or credentials. Changes must follow secure coding practices appropriate to the repository (e.g., input sanitization, strict CORS policies, safe dependency usage).

---

## 4. Pull Request Review & Rejection Criteria

All Pull Requests are reviewed before being merged into `develop`. A Pull Request may be **rejected** during review if it:

- Falls outside the agreed roadmap scope without prior discussion.
- Introduces security vulnerabilities or weakens existing protections.
- Lacks appropriate tests or delivers low-quality, hard-to-maintain code.
- Targets the wrong branch (e.g., `main` instead of `develop`).

---

## License

By contributing to any Herrcht repository, you agree that your contributions will be licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)** (unless explicitly stated otherwise in a specific repository's `LICENSE` file)[cite: 1].