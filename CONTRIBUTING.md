# Contributing

Thanks for helping with xl-jwt. Open an issue first for a large change.

## Workflow

- `main` is the only long-lived branch, and every release tag is cut from it.
- Fork the repository and create a branch such as `fix/...` or `feature/...`.
- Open a pull request against `main`. A maintainer reviews it and merges it.

## Setup

Install [xlang](https://github.com/hasirciogluhq/xlang), then:

```sh
xl pkg install           # the packages of xlang.toml
xl check src/index.xl    # type-check
xl test                  # inline tests and test/*.test.xl
```

## Before opening a pull request

- Both commands above pass. CI runs them on Linux and Windows.
- New behavior has a test, next to the code (`@test`) or in `test/*.test.xl`.
- Commit messages are short [Conventional Commits](https://www.conventionalcommits.org/) (`feat: ...`, `fix: ...`). release-please
  picks the version from them; do not push version tags or edit `CHANGELOG.md` and `.release-please-manifest.json` by hand.

## Developer Certificate of Origin

Sign off every commit (`git commit -s`). By signing off you certify the [DCO](https://developercertificate.org/).

## Security and conduct

Report vulnerabilities privately, see [SECURITY.md](SECURITY.md). The [Code of Conduct](CODE_OF_CONDUCT.md) applies to everybody.

## License

Your contributions are licensed under the [Apache License 2.0](LICENSE).
