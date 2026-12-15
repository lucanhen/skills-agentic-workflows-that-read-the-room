# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Latest GitHub Updates

### npm to end direct publishing with bypass-2FA tokens

npm is targeting February 28, 2027, to end direct publishing with granular access tokens that bypass two-factor authentication. Those tokens will expire automatically when the change takes effect.

- If your CI workflow uses one of these tokens, switch to trusted publishing to keep publishing directly from CI.
- Alternatively, use a bypass-2FA token for staged publishing, where a maintainer approves each release with 2FA.

*Source: [GitHub Changelog, December 14, 2026](https://github.blog/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/)*

### Package firewall now supports Python packages

GitHub package firewall now checks Python packages pulled from PyPI against your enterprise's policy, the same protection it already gave npm installs.

- Block packages with known malware advisories or vulnerabilities at or above a severity you choose.
- Set a minimum package age before a package can be installed.

Python support is in public preview for GitHub Enterprise Cloud and is free during the preview period.

*Source: [GitHub Changelog, December 14, 2026](https://github.blog/changelog/2026-12-14-package-firewall-now-supports-pypi-packages/)*

### Programmatic tool calling in GitHub Copilot

Programmatic tool calling lets the model write a short JavaScript program that chains dependent tool calls, loops over items, and returns only the final result. This means fewer model round trips for multi-step tasks.

- It is in public preview for all GitHub Copilot plans and is off by default.
- In Copilot CLI (v1.0.123+), run `/settings programmaticToolCalling on`, then restart Copilot CLI.
- Every program and tool call still goes through your normal permission prompts, hooks, and sandbox settings.

*Source: [GitHub Changelog, December 10, 2026](https://github.blog/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/)*

### Issue artifacts are now generally available

Issue artifacts attach agent-generated outputs, such as plans, research, links, and visualizations, directly to an issue. They give coding agents context and give teams a durable record of the work.

- On GitHub.com, open an issue and select **Add artifact**.
- Other tools that use GitHub CLI can run `gh issue artifact` to create, edit, list, view, download, and delete artifacts.
- Available for GitHub Free, GitHub Team, and GitHub Enterprise Cloud on GitHub.com.

*Source: [GitHub Changelog, December 10, 2026](https://github.blog/changelog/2026-12-10-issue-artifacts-ga/)*

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.
