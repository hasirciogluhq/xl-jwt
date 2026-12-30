# xl-jwt

Signs, verifies and decodes JSON Web Tokens, for [xlang](https://github.com/hasirciogluhq/xlang).

[![release](https://github.com/hasirciogluhq/xl-jwt/actions/workflows/release.yml/badge.svg)](https://github.com/hasirciogluhq/xl-jwt/actions/workflows/release.yml)

## Example

```xlang
from "std" import String, Option, Result, println
from "github.com/hasirciogluhq/xl-jwt" import Algorithm, Claims, Signer, SignOptions, Verifier, VerifyOptions
from "github.com/hasirciogluhq/xl-jwt" import signingKey, verifyingKey

@entry fn main() -> i32 {
    local secret = String("a secret of at least 32 bytes, please")

    local signing = SignOptions()
    signing.lifetime = Option.Some(3600)
    signing.issuer = Option.Some(String("my-app"))
    local signer = Signer(signingKey(Algorithm.HS256, &secret).unwrap(), signing)

    local claims = Claims()
    claims.text("sub", "42")
    claims.boolean("admin", true)
    local token = signer.sign(&claims).unwrap()

    local checks = VerifyOptions()
    checks.issuers.push(String("my-app"))
    local verifier = Verifier(verifyingKey(Algorithm.HS256, &secret).unwrap(), checks)

    switch verifier.verify(&token) {
        case Result.Ok(payload) { println("user {}", &payload.text("sub").unwrap()) }
        case Result.Err(e) { println("refused: {}", &e) }
    }
    return 0
}
```

## Status

All of the scope below works and is tested on Linux, macOS and Windows. Until version 1.0 the API may still change.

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

The caller can also ask for claims that must be there and for a highest age. The cache of verified tokens is off unless asked for;
the time is checked again on each use of it.

## Use

- `signingKey` and `verifyingKey` take the secret itself for HMAC and PEM text for the others: PKCS#8, PKCS#1 or SEC1 private keys, and
  public keys or certificates. Each key is for one algorithm.
- An HMAC secret must be as long as the hash (32, 48 or 64 bytes) and an RSA key must have 2048 bits or more, as RFC 7518 asks.
- `Signer` and `Verifier` are made once and used for every token, from several threads if needed.
- `Verifier` takes several keys. A key with an id is used for tokens with that `kid`, which lets keys be replaced one by one.
- Every failure is a `JwtError` that says why: `Expired`, `BadSignature`, `WrongClaim(Claim.Issuer)` and so on.
- `decodeUnverified` reads a token without checking it. Its content is not to be trusted.

## Speed

Microseconds for one whole token with a payload of 100 bytes, on an Apple M3, one thread, built with `-O3`:

| Algorithm | Sign | Verify | Verify from the cache |
| --- | --- | --- | --- |
| HS256 | 0.6 | 0.9 | 0.3 |
| HS512 | 0.8 | 1.1 | 0.3 |
| EdDSA | 9.4 | 32 | 0.3 |
| ES256 | 15 | 20 | 0.3 |
| ES384 | 40 | 62 | 0.3 |
| ES512 | 61 | 92 | 0.3 |
| RS256, PS256 (2048 bits) | 380 | 13 | 0.4 |

Build your program with `xl build -O3`. Without the flag nothing is optimized, and signing and verifying can take two to three times as
long.

A key is prepared once, so keep it. Preparing a public key for ES256 takes about 80 microseconds.

It is not for:

- Unsigned tokens (`none`)
- Encrypted tokens (JWE)
- Fetching keys over the network

## Install

```sh
xl pkg install github.com/hasirciogluhq/xl-jwt
```

## Contributing

Contributions are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems [privately](SECURITY.md).

## License

[Apache License 2.0](LICENSE)
