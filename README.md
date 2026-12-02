# setup-effigy

GitHub Action to download and cache the [Effigy](https://github.com/inflatable-cookie/effigy) task runner.

## Quick start

Install the latest Effigy release:

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: inflatable-cookie/setup-effigy@v1
  - run: effigy test
```

Pin a specific release when reproducible CI builds are required:

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: inflatable-cookie/setup-effigy@v1
    with:
      version: '0.17.0'
  - run: effigy test
```

## Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `version` | No | `'latest'` | Effigy version to install (e.g. `'0.17.0'`, `'v0.17.0'`, or `'latest'`) |
| `token` | No | `github.token` | GitHub token for GitHub API requests and downloading release assets |

## Outputs

| Name | Description |
|------|-------------|
| `version` | The resolved Effigy version installed (e.g. `0.17.0`) |
| `cache-hit` | Whether the binary was restored from cache (`true`/`false`) |

## Platform support

| Runner OS | Architecture | Rust triple |
|-----------|-------------|-------------|
| Linux | x86_64 | `x86_64-unknown-linux-gnu` |
| Linux | ARM64 | `aarch64-unknown-linux-gnu` |
| macOS | ARM64 (Apple Silicon) | `aarch64-apple-darwin` |
| macOS | x86_64 (Intel) | `x86_64-apple-darwin` |

Linux note: the downloaded GNU/Linux binaries are built on an Ubuntu 22.04
baseline and target `glibc >= 2.35`.

## Caching

When `version` is omitted or set to `'latest'`, the action resolves the latest
GitHub release tag to a concrete version before looking up the cache. The
downloaded binary is cached using `actions/cache@v4` with key
`effigy-{version}-{triple}`. Subsequent runs with the same resolved version and
platform restore the binary from cache, and new Effigy releases automatically
get a fresh cache key.

## Full example

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: inflatable-cookie/setup-effigy@v1
      - run: effigy test
```

## License

MIT
