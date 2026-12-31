# Contributing to php-distroless

Bug reports, fixes and ideas are welcome, in Vietnamese or English. Please read the
[code of conduct](https://github.com/semi-system/.github/blob/main/CODE_OF_CONDUCT.md) first. Security problems do **not** go into an issue: see [SECURITY.md](SECURITY.md).

## Reporting a bug

Use the [issue form](https://github.com/semi-system/php-distroless/issues/new/choose). The exact image tag or digest and a way to reproduce the problem
help most. Everybody can read an issue: remove passwords, keys, addresses and hostnames first.

## Building and testing

```sh
docker build --build-arg PHP_VERSION=8.5 --build-arg PHP_FLAVOR=cli -t php-distroless:8.5-cli .
docker run --rm php-distroless:8.5-cli -v
docker run --rm php-distroless:8.5-cli -m    # loaded extensions
```

Try every PHP version and both flavors (`cli`, `fpm`) that your change touches.

## What is easy to miss

- **The PHP versions are listed twice** in `.github/workflows/build.yml`: in the `supported` and the `merge` matrix.
- **A new extension makes the image larger for everyone.** Say which kind of application needs it.
- **There is no shell in the image,** so nothing at runtime can depend on one.
- **Version bumps are automatic.** Renovate updates the pinned versions every week, so a pull request
  for one is only needed when it takes a code change as well.

## Pull requests

1. One focused change, from a branch of `main`.
2. Commit messages follow Conventional Commits (`fix:`, `feat:`, `ci:`, `docs:`).
3. The checks of the pull request pass. They build and scan, and publish nothing.
4. The description says what changes for whoever uses php-distroless, and how it was tested.

What you contribute is under the [Apache License 2.0](LICENSE), like the rest.
