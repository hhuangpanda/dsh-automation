# AGENTS.md

## Releases

- Merging a `package.json` version bump to `main` runs `.github/workflows/release.yml`: npm publish, tag `v<version>`, GitHub Release with auto-generated notes. Never publish by hand.
- Bump the version in any PR users should receive. Skip it for docs/CI-only changes.
- PR title: `<version>: <what users saw or get>`. It becomes the release notes shown in the DSH plugin market.
- Update the README compatibility table only when supported DSH versions change.

## Before a PR

`pnpm check && pnpm lint && pnpm test:coverage && pnpm build` (coverage thresholds are enforced by CI and the release job).

## Docs

Keep `*.md` and `*.zh.md` in sync.
