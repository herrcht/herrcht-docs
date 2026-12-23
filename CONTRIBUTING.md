# Contributing to Herrcht Docs

Thank you for helping improve the **Herrcht** documentation!

Before contributing, please review our organization-wide guidelines (roadmap alignment, Git workflow, branching, testing, and review criteria):

- **General Contribution Guidelines:** [`source/contributing/general-guidelines.md`](source/contributing/general-guidelines.md)
- **Roadmap (GitHub Projects):** [https://github.com/orgs/herrcht/projects/2](https://github.com/orgs/herrcht/projects/2)
- **Central Discussions:** [https://github.com/herrcht/herrcht-launcher-web/discussions](https://github.com/herrcht/herrcht-launcher-web/discussions)
- **Code of Conduct:** [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)

## Repository-Specific Rules (`herrcht-docs`)

- **Language:** Write all documentation in **English**. Localized versions (such as `pt-BR`) may be added later in a structured translation workflow.
- **Format:** Use **Markdown (`.md`)** parsed by Sphinx via `myst-parser`. Keep headings clean and hierarchical (`#`, `##`, `###`).
- **Build Locally Before Opening a PR:**
```bash
  source .venv/bin/activate
  make html

```

Verify that there are no broken internal links or Sphinx build warnings.

* **No Duplicate Legacy Pages:** When migrating wiki pages into `source/`, consolidate duplicate PT/EN files into a single English source of truth.
* **Cross-Repository Links:** Point to the canonical documentation portal (`https://herrcht-docs.fgd-sys.site/` or the published Sphinx site) rather than duplicating general rules across repositories.
