# xl-jwt

Signs, verifies and decodes JSON Web Tokens, for [xlang](https://github.com/hasirciogluhq/xlang).

[![release](https://github.com/hasirciogluhq/xl-jwt/actions/workflows/release.yml/badge.svg)](https://github.com/hasirciogluhq/xl-jwt/actions/workflows/release.yml)

## Scope

It is for:

- Signing, verifying and decoding tokens ([RFC 7519](https://www.rfc-editor.org/rfc/rfc7519))
- HS256, HS384, HS512, RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384, ES512 and EdDSA
- Checks of `exp`, `nbf`, `iat`, `aud`, `iss` and `sub`, with a tolerance for the clock
- A cache of verified tokens, off unless asked for

It is not for:

- Unsigned tokens (`none`), and choosing the algorithm by the header of a token: the caller names the ones it accepts
- Encrypted tokens (JWE)
- Fetching keys over the network

## Status

The project has just started and has no release yet.

## Install

After the first release:

```sh
xl pkg install github.com/hasirciogluhq/xl-jwt
```

## Contributing

Contributions are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems [privately](SECURITY.md).

## License

[Apache License 2.0](LICENSE)
