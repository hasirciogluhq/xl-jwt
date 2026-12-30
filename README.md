# xl-jwt

Signs, verifies and decodes JSON Web Tokens, for [xlang](https://github.com/hasirciogluhq/xlang).

[![release](https://github.com/hasirciogluhq/xl-jwt/actions/workflows/release.yml/badge.svg)](https://github.com/hasirciogluhq/xl-jwt/actions/workflows/release.yml)

## Status

The project has just started: the package has no code to use and no release yet. This page says what it is built to do.

## Goals

- **Fast**: a key is prepared once and used for every token, and a verified token can be kept in a cache.
- **Strict**: the caller names the algorithms it accepts. The header of a token never chooses one.
- **All xlang**: no C library. The cryptography comes from [xl-crypto](https://github.com/hasirciogluhq/xl-crypto).

## Scope

Signing, verifying and decoding tokens ([RFC 7519](https://www.rfc-editor.org/rfc/rfc7519)) with these algorithms
([RFC 7518](https://www.rfc-editor.org/rfc/rfc7518), [RFC 8037](https://www.rfc-editor.org/rfc/rfc8037)):

| Algorithms | Signature | Key |
| --- | --- | --- |
| HS256, HS384, HS512 | HMAC with SHA-2 | a shared secret |
| RS256, RS384, RS512 | RSA PKCS#1 v1.5 | an RSA key pair |
| PS256, PS384, PS512 | RSA-PSS | an RSA key pair |
| ES256, ES384, ES512 | ECDSA on P-256, P-384 and P-521 | an EC key pair |
| EdDSA | Ed25519 | an Ed25519 key pair |

Verification also checks the claims:

| Claim | Check |
| --- | --- |
| `exp`, `nbf`, `iat` | the time, with a tolerance for the clock |
| `iss`, `sub`, `aud` | the values the caller expects |

The cache of verified tokens is off unless asked for.

It is not for:

- Unsigned tokens (`none`)
- Encrypted tokens (JWE)
- Fetching keys over the network

## Install

After the first release:

```sh
xl pkg install github.com/hasirciogluhq/xl-jwt
```

## Contributing

Contributions are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems [privately](SECURITY.md).

## License

[Apache License 2.0](LICENSE)
