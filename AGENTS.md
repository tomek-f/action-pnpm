# AGENTS.md

## Overview

`tomek-f/action-pnpm` is a composite GitHub Action defined in `action.yml` that disables Husky (`HUSKY=0`), optionally configures `~/.npmrc` from `NPM_READ_TOKEN`, and runs `pnpm/setup` with Node.js and caching.

## Editing & Validation

- Pin third-party GitHub Actions in `action.yml` to full commit SHAs with a version comment (e.g. `# v3.2.0`).
- Never interpolate `${{ inputs.* }}` directly inside `run:` shell commands; pass inputs through `env:` to prevent template injection.
- After modifying `action.yml`:
  - Validate YAML syntax.
  - Run `zizmor .` and verify there are 0 findings.
