# xl-jwt

Signs, verifies and decodes JSON Web Tokens, for the xlang programming language. README.md says what belongs in the package.

## Commits

- Never add `Co-Authored-By` trailers or any AI attribution to commits, pull requests, tags or release notes unless explicitly asked.
- Write short [Conventional Commits](https://www.conventionalcommits.org/) (`feat: ...`, `fix: ...`) that say what changed, signed off (`git commit -s`).
- release-please makes the releases from them; never edit `CHANGELOG.md` or `.release-please-manifest.json`, or push a version tag, by hand.

## Rules

- Repository content is English.
- `src/index.xl` is the facade: it only exports what users import.
- New behavior needs a test. A limit or a bounds check needs one that goes past it.
- A dependency in `xlang.toml` is pinned to a release tag and has to be in the package index.

## Development

```sh
xl check src/index.xl
xl test          # inline tests and test/*.test.xl
```
