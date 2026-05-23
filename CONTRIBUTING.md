# Contributing to Free For Charity

Thanks for your interest in contributing! This is the **default contributing guide** for all FreeForCharity repos. Individual repos may add their own `CONTRIBUTING.md` to override.

## Who we are

Free For Charity is a volunteer-run organization that donates websites and infrastructure to verified 501(c)(3) nonprofits. Contributions are welcome from anyone willing to help charities thrive.

## Ways to contribute

- **Bug reports** — open an issue with reproduction steps
- **Feature suggestions** — open an issue describing the use case (which charity benefits, how)
- **Pull requests** — fix a bug, add a feature, improve docs
- **Sponsor a nonprofit** — refer a verified 501(c)(3) to apply for a free FFC site

## Pull request workflow

1. Fork the repository and create a branch off `main`
2. Make your changes — keep commits small and focused
3. Use [Conventional Commits](https://www.conventionalcommits.org/) style: `feat:`, `fix:`, `chore:`, `docs:`, etc.
4. **Sign your commits** — `main` requires verified GPG/SSH signatures across all FFC repos. See [GitHub's commit signing guide](https://docs.github.com/en/authentication/managing-commit-signature-verification)
5. Open a PR with a summary and test plan
6. CI must pass (Dependabot, CodeQL, project-specific tests). Branch protection blocks merges otherwise
7. A maintainer reviews. We aim for first response within a week

## Code style

- **Folder naming**: kebab-case (e.g. `site-assets`, `page-templates`)
- **File naming**: follow existing convention in the repo
- **Comments**: explain *why*, not *what*. Well-named identifiers do the latter

## Security

Never commit secrets, API tokens, or `.env` files. Use GitHub Secrets for CI and `.env.local` (git-ignored) for development. If you find a vulnerability, see [SECURITY.md](https://github.com/FreeForCharity/.github/blob/main/SECURITY.md).

## Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](https://github.com/FreeForCharity/.github/blob/main/CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## Questions

clarkemoyer@freeforcharity.org
