<table><tr>
<td><img src="https://github.com/Bedatty-Engineering.png" alt="Bedatty Engineering" width="80" /></td>
<td><h1>Bedatty Engineering <code>.github</code></h1></td>
</tr></table>

Default community files for a **personal projects** GitHub organization (portfolio / public work).

This repository centralizes:

- the organization’s public profile;
- default issue and pull request templates;
- community files reused across those repositories.

## How these defaults are used

The repository holds reusable community guidance and the organization's public profile. GitHub displays `profile/README.md` on the organization page and applies default community health files when a project does not provide its own.

```mermaid
flowchart LR
  Maintainers["🧑‍💻 Maintainers"] --> Community["📚 Community files"]
  Community --> Templates["📝 Issue and PR templates"]
  Community --> Policies["🛡️ Contribution and safety policies"]
  Profile["🌐 profile/README.md"] --> OrgPage["🏢 Organization profile"]
  Templates --> Repos["📦 Repositories without local overrides"]
  Policies --> Repos
```

## License by repository type *(org-wide default)*

Repositories in this organization are **not** all the same license. Pick the license from **what the repo is**—then add that project’s own `LICENSE` file. *(Heuristic only, not legal advice; details for maintainers in [`CONTRIBUTING.md`](CONTRIBUTING.md#license-defaults-heuristic-not-legal-advice).)*

| Repository type | Default license | Notes |
|-----------------|-----------------|--------|
| **Utilities**, **GitHub Actions**, **libraries** | **MIT** | Tooling, composites, reusable workflows consumed as code, small shared libs. |
| **Shareable infra / IaC** (Terraform modules, CDK constructs, reusable stacks) | **Apache 2.0** | Favors reuse in corporate/infra contexts; includes a patent grant. |
| You want to **push back on closed commercial** reuse of the same code | **GPL** | Copyleft—**rarely** worth the friction for small personal projects. |

**This repo** (Bedatty-Engineering `.github`): templates and docs only → licensed under [**MIT**](LICENSE).

## Structure

- `profile/README.md`: organization's public README.
- `.github/ISSUE_TEMPLATE/`: default issue forms *(bug, feature, documentation)*.
- `.github/PULL_REQUEST_TEMPLATE/`: pull request templates *(default + docs-only)*.
- `CONTRIBUTING.md`: contribution guide *(includes maintainer notes, e.g. default license heuristics)*.
- `GOVERNANCE.md`: how decisions are made in this personal org and what this repo controls.
- `CODE_OF_CONDUCT.md`: expected behavior in org spaces *(Contributor Covenant, org-scoped)*.
- `SUPPORT.md`: expected support channels.
- `SECURITY.md`: coordinated vulnerability disclosure and security policy.
- `FUNDING.yml`: sponsor links *(GitHub Sponsors)*.
- `CODEOWNERS`: default ownership for this repository.
- `LICENSE`: MIT *(this repository’s default; other org repos may differ)*.

---

## Related

| Topic | Document |
|-------|----------|
| Contributing & license heuristics | [`CONTRIBUTING.md`](CONTRIBUTING.md) |
| Governance | [`GOVERNANCE.md`](GOVERNANCE.md) |
| Code of Conduct | [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) |
| MIT license *(this repository)* | [`LICENSE`](LICENSE) |
| Help, issues, expectations | [`SUPPORT.md`](SUPPORT.md) |
| Security reports | [`SECURITY.md`](SECURITY.md) |

---

<p align="center">
  <a href="https://github.com/Bedatty-Engineering"><strong>Bedatty Engineering</strong></a> — personal projects and experiments<br />
  <sub>Thank you for stopping by.</sub>
</p>