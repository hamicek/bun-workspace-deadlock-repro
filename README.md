# bun-workspace-deadlock-repro

Minimal reproduction case for a `bun install` deadlock that
manifests inside a Linux Docker container when a workspace plug-in
package mixes a `workspace:*` sibling dep with a registry semver
dep in the same `dependencies` block. macOS bun 1.3.13 installs the
same package.json in <1s; the deadlock is Linux-container-specific.

See the upstream issue at https://github.com/oven-sh/bun/issues/<TBD>
for the strace + investigation context.

## Repro

```bash
# Linux x86_64 Docker container (or any Ubuntu 24.04 with Bun 1.3.13).
# Auth token for @charon scope must be in your ~/.npmrc -- this
# repo uses a private Gitea registry as the example. Any registry
# that requires auth + delivers `@charon/core@^0.1.2` would work.

bun install
# Stalls indefinitely past "Resolving dependencies".
```

## What's in here

- `package.json` -- root workspace declaration with `packages/*`.
- `.npmrc` -- pins the `@charon` scope at the example registry.
- `packages/lib/package.json` -- empty library, just name + version.
- `packages/plug/package.json` -- mixes `workspace:* (sibling)` and
  `^0.1.2 (registry)` in the same `dependencies` block. This is the
  exact combination that triggers the deadlock.

Four source files, no source code, no devDependencies, no postinstall
scripts. The deadlock is purely in resolution.

## Diagnostic data

strace on the stuck bun process captures four worker threads waiting
on two mutex addresses with no timeout, no IO:

```
[pid 432] futex(0x4d4663082ac, FUTEX_WAIT_PRIVATE, 1, NULL <unfinished>
[pid 431] futex(0x4d4663082ac, FUTEX_WAIT_PRIVATE, 1, NULL <unfinished>
[pid 430] futex(0x64bfc14,     FUTEX_WAIT_PRIVATE, 1, NULL <unfinished>
[pid 429] futex(0x64bfc14,     FUTEX_WAIT_PRIVATE, 1, NULL <unfinished>
[pid 428] read(9, "\1\0\0\0\0\0\0\0", 8) = 8  (eventfd loop)
```

(addresses will differ across runs; the pattern -- two distinct mutex
addresses, four threads stalled with no timeout -- holds.)

## What was tried

| Workaround | Result |
|---|---|
| `--ignore-scripts` | still hangs |
| `--no-progress` + explicit `--registry` | still hangs |
| `--frozen-lockfile` (with committed lock) | still hangs |
| Cache wipe (`rm -rf ~/.bun/install/cache ~/.cache/bun`) | still hangs |
| `bun-version: latest` (setup-bun) | resolves to 1.3.13, still hangs |
| Replace `workspace:*` with `npm:<name>@^x.y.z` alias | still hangs in CI |

## Environment

- Bun: 1.3.13 (build bf2e2cec) from `curl -fsSL https://bun.sh/install`.
- OS: Ubuntu 24.04 in `docker.gitea.com/runner-images:ubuntu-latest`.
- Host: Linux x86_64.

## Cross-platform note

The same package.json on macOS bun 1.3.13 (Apple Silicon) completes
`bun install` in under one second. The deadlock is specific to the
Linux build of bun running inside the workflow container.
