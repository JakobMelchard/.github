# .github

Shared CI for the `JakobMelchard` and `lilfeelz` repos: reusable workflows, composite
actions, prek hooks, lint and tsconfig bases, and the Renovate preset. Public, so any repo
can call it.

## Use

Pin a release tag, never `@main`:

```yaml
jobs:
  ci:
    uses: JakobMelchard/.github/.github/workflows/go.yml@vX.Y.Z
```

```json
{ "extends": ["github>JakobMelchard/.github//renovate/default"] }
```

- [REFERENCE.md](REFERENCE.md): every workflow, with caller examples
- [hooks/](hooks/README.md): prek hooks, tagged `hooks-vX.Y.Z`
- [config/](config/README.md): `@jakobmelchard/config`, tagged `config-vX.Y.Z`
- [CONTRIBUTING.md](CONTRIBUTING.md): rules for every repo

## Layout

```text
.github/workflows/   reusable workflows and this repo's CI
actions/             composite actions
hooks/               prek hooks
config/              eslint, prettier and tsconfig bases
renovate/            Renovate preset
workflow-templates/  starter callers
scripts/             CI scripts and Bats tests
profile/             public org profile
```

## Development

```sh
prek install && prek run --all-files
bats scripts/test
npm ci --prefix actions/docs && npm run check --prefix actions/docs
```
