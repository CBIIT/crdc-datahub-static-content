# crdc-datahub-static-content

A repository to hold static content for the CRDC Submission Portal (CRDC-DH) project.

## Publishing Process

1. Draft your changes in a feature branch based on the `dev` branch.
2. Submit a pull request targeting the `dev` branch for review and approval.
3. Once approved, merge the pull request to publish the changes to the `dev` environment.
4. Promote changes through LINEAR MERGING PROCESS, ensuring that each environment is updated in sequence (e.g., `dev` → `qa` → `stage` → `prod`).

> [!WARNING]
> Do **not** merge changes directly to higher environments without following the linear merging process.

## Content

- [Release notes](./content/release-notes.md): the complete release history, rendered
  as Markdown by the application's Release Notes page.
- Place future content in separately named files or directories under `content/`.

## Release version

- [Release version](./config/version.json): the version number displayed as
  "Current Version" in the application footer.

```json
{
  "version": "X.X.X"
}
```

- The file must contain a single `version` property holding a string in the format
  `X.X.X`, where each part is 1-4 digits (e.g. `3.7.2`). This is enforced on pull requests
  by the [Validate Version File](./.github/workflows/validate-version.yml) workflow.
- The application displays the value as-is and does **not** validate its format. The workflow
  is the only gate, so the versioning format can be changed by updating the workflow and this
  file, without releasing a new version of the application.
- Update `config/version.json` in the same pull request that adds the matching entry to
  the release notes.
- If the file cannot be loaded, is not valid JSON, or has no non-blank string `version`, the
  footer displays `N/A`.
- GitHub caches raw files for a few minutes, so a change may take a moment to appear.

## Temporary configuration

- [Netrias URL](./config/netrias-url.txt): the HTTPS destination for both
  Pre-Submission Check buttons. Keep this file to a single URL.
- The file must contain exactly one URL that starts with a lowercase `https://` and a host,
  with no spaces or extra lines. A single trailing newline is allowed. This is enforced on
  pull requests by the [Validate Netrias URL](./.github/workflows/validate-netrias-url.yml)
  workflow.
- Each application tier reads `config/netrias-url.txt` from its corresponding
  branch when NETRIAS is enabled and retains the URL until the app is reloaded.
- Publish this file before deploying the app changes. The buttons remain disabled
  while loading or if the URL cannot be loaded or does not use HTTPS.

## Environments

Each application tier reads the same file path from its corresponding GitHub
branch: `dev2` reads `dev2`, `prod` reads `prod`, and so on.

The browser fetches public content directly from:

```text
https://raw.githubusercontent.com/CBIIT/crdc-datahub-static-content/refs/heads/{tier}/content/release-notes.md
https://raw.githubusercontent.com/CBIIT/crdc-datahub-static-content/refs/heads/{tier}/config/version.json
```

## Markdown and annotations

Use standard Markdown; the application does not execute raw HTML or MDX.
Front matter and HTML comments are not currently supported as hidden annotations
and can appear as visible text.
