# pr-assets

Public visual assets (screenshots, recordings, and diagrams) embedded in GitHub pull requests, issues, and documentation.

## Directory Layout

- **Pull requests**: `github/<owner>/<repo>/pr-<number>/<platform-or-topic>/<file>`
- **Issues / discussions**: `github/<owner>/<repo>/issue-<number>/<file>`
- **General docs / notes**: `misc/<YYYY-MM>/<slug>/<file>`

## Usage Guidelines

- **Pin URLs to a commit SHA**: Always embed images using commit-pinned raw URLs (`https://raw.githubusercontent.com/rock2z/pr-assets/<commit-sha>/<path>`) rather than `main`, so links stay immutable across future reorganizations.
- **Regular Git blobs only**: Keep files lightweight (PNG, WebP, JPEG) and do not use Git LFS, ensuring `raw.githubusercontent.com` renders reliably via GitHub Camo.
- **No sensitive data**: Never upload unredacted secrets, credentials, host keys, or private tokens.
