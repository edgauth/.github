# EdgAuth

EdgAuth is an OAuth 2.0 and OpenID Connect (OIDC) compatible authentication and authorization server (IdP) that runs on Cloudflare Workers. By leveraging Cloudflare’s edge infrastructure, it aims to provide a reusable, low-cost, and scalable shared authentication platform that reduces the burden of building authentication functionality separately for each service.

This repository provides the foundational components that make up EdgAuth as independent packages: JOSE, JWT, DPoP, PKCE, and scope-based authorization. Each package uses the Web Crypto API as its shared cryptographic foundation and can be used in both Edge and Node.js environments.

## Packages

| Package                                       | Role                                                               |
| --------------------------------------------- | ------------------------------------------------------------------ |
| [`@edgauth/jose-core`](./jose-core/README.md) | Low-level handling of strict base64url and Compact JWS             |
| [`@edgauth/jwt`](./jwt/README.md)             | JWT issuance, signature verification, and common claim validation  |
| [`@edgauth/dpop`](./dpop/README.md)           | DPoP proof verification, JWK thumbprints, and Access Token binding |
| [`@edgauth/pkce`](./pkce/README.md)           | PKCE S256 generation and verification                              |
| [`@edgauth/scope`](./scope/README.md)         | Scope authorization at the organization and resource level         |

## Common Features

* **Web Crypto API based**: Cryptographic operations use `globalThis.crypto.subtle` and, where needed, `globalThis.crypto.getRandomValues`.
* **TypeScript First**: Public APIs and errors can be handled in a type-safe way.
* **Framework Agnostic**: Does not depend on HTTP framework-specific requests, responses, or middleware.
* **Minimal runtime dependencies**: `jose-core`, `dpop`, `pkce`, and `scope` have no external runtime dependencies. `jwt` uses only EdgAuth’s internal `@edgauth/jose-core`.
* **Explicit validation conditions**: Conditions such as algorithm allowlists, time, expected issuer, and expected audience are supplied by the caller.

A runtime environment with Web Crypto API support is required. See each package’s README for its supported scope and required APIs.

## Responsibilities Between Packages

```mermaid
flowchart LR
    jose["@edgauth/jose-core<br/>base64url / Compact JWS"]
    jwt["@edgauth/jwt<br/>JWT claims / kid selection"]
    dpop["@edgauth/dpop<br/>DPoP proof verification"]
    pkce["@edgauth/pkce<br/>PKCE S256"]
    scope["@edgauth/scope<br/>authorization"]

    jose --> jwt
```

* `jose-core` is responsible for base64url, Compact JWS decomposition, signing, and signature verification.
* `jwt` is built on top of `jose-core` and is responsible for JWT issuance and claim validation, including `iss`, `aud`, `exp`, `nbf`, and `iat`.
* `dpop` is responsible for consistency validation of DPoP proofs and Access Token binding using `cnf.jkt`. Proof issuance and replay storage are out of scope.
* `pkce` is responsible for PKCE S256 generation and verification for OAuth 2.0 / OpenID Connect.
* `scope` determines whether an authenticated role and requested scope are authorized, including organization and resource boundaries.

## JOSE Core

`@edgauth/jose-core` provides low-level JOSE primitives shared across EdgAuth packages. It does not perform semantic validation of JWT claims, JWKS retrieval, or DPoP-specific validation.

* **English documentation**: [jose-core/README.md](./jose-core/README.md)
* **Japanese documentation**: [jose-core/doc/jp/README.md](./jose-core/doc/jp/README.md)

### Main Features

* Strict base64url encode / decode
* Compact JWS decomposition
* Compact JWS signing and signature verification
* Support for `ES256`, `PS256`, `RS256`, and `Ed25519`

### Public API

```ts
import {
  base64UrlToBytes,
  bytesToBase64Url,
  decomposeCompactJws,
  signCompactJws,
  verifyCompactJwsSignature,
  JoseCoreError,
} from "@edgauth/jose-core";
```

## JWT

`@edgauth/jwt` performs JWT issuance and verification on top of Compact JWS. It does not retrieve keys; the caller passes a resolved `CryptoKey` or JWK.

* **English documentation**: [jwt/README.md](./jwt/README.md)
* **Japanese documentation**: [jwt/doc/jp/README.md](./jwt/doc/jp/README.md)

### Main Features

* JWT issuance from caller-provided claims
* Signature verification based on an algorithm allowlist
* Key selection by `kid`
* Validation of `typ`, `iss`, `aud`, `exp`, `nbf`, `iat`, and required claims
* Throwing APIs and result-style APIs for Guards

### Public API

```ts
import {
  signJwt,
  verifyJwt,
  verifyJwtGuard,
  JwtVerifyError,
} from "@edgauth/jwt";
```

### Usage Example

```ts
const now = Math.floor(Date.now() / 1000);

const jwt = await signJwt(
  {
    iss: "https://issuer.example.com",
    sub: "user_123",
    aud: "https://api.example.com",
    iat: now,
    exp: now + 300,
  },
  {
    alg: "ES256",
    kid: "key-2026-01",
    privateKey,
  },
);

const verified = await verifyJwt(jwt, {
  keys: [{ kid: "key-2026-01", alg: "ES256", publicKey }],
  allowedAlgs: ["ES256"],
  expectedIss: "https://issuer.example.com",
  expectedAud: "https://api.example.com",
  now,
});
```

## DPoP

`@edgauth/dpop` verifies DPoP proof JWTs and Access Token binding.

* **English documentation**: [dpop/README.md](./dpop/README.md)
* **Japanese documentation**: [dpop/doc/jp/README.md](./dpop/doc/jp/README.md)

### Main Features

* Verification of DPoP proof signatures, time, HTTP method, and target URI consistency
* Verification of optional `nonce` and `ath` claims
* Calculation of RFC 7638 JWK SHA-256 thumbprints
* Verification of DPoP Access Token binding using `cnf.jkt`

### Public API

```ts
import {
  jwkThumbprintSha256,
  verifyDpopBinding,
  verifyDpopProofIntegrity,
  DpopVerifyError,
} from "@edgauth/dpop";
```

### Usage Example

```ts
const proof = await verifyDpopProofIntegrity(
  {
    dpopProof,
    expectedHtm: "POST",
    expectedHtu: "https://api.example.com/resource",
    accessToken,
  },
  {
    allowedAlgs: ["ES256"],
    now: Math.floor(Date.now() / 1000),
  },
);

const jkt = await jwkThumbprintSha256(proof.jwk);
verifyDpopBinding(expectedJkt, jkt);
```

## PKCE

`@edgauth/pkce` provides PKCE S256 processing for OAuth 2.0 / OpenID Connect. The `plain` method is not supported.

* **English documentation**: [pkce/README.md](./pkce/README.md)
* **Japanese documentation**: [pkce/doc/jp/README.md](./pkce/doc/jp/README.md)

### Main Features

* Generation of `code_verifier`
* Calculation of `code_challenge`
* Matching of `code_verifier` and `code_challenge`
* Result-style APIs for Guards

### Public API

```ts
import {
  createPkce,
  generateVerifier,
  computeChallenge,
  verifyPkce,
  verifyPkceGuard,
} from "@edgauth/pkce";
```

### Usage Example

```ts
const pkce = await createPkce();

const ok = await verifyPkce(
  pkce.codeVerifier,
  pkce.codeChallenge,
);
```

## Scope Checker

`@edgauth/scope` is an authorization checker that evaluates requested scopes together with organization and resource boundaries. It does not manage users, sessions, or role assignments.

* **English documentation**: [scope/README.md](./scope/README.md)
* **Japanese documentation**: [scope/doc/jp/README.md](./scope/doc/jp/README.md)

### Main Features

* Role-based scope checks
* Prevention of incorrect authorization by combining organization IDs, resource IDs, and scope names
* Explicit decision results for auditing and debugging
* Explicit organization- and resource-level superusers without wildcard scopes

### Public API

```ts
import {
  defineScopes,
  defineScopeCatalog,
  defineRoles,
  createScopeChecker,
} from "@edgauth/scope";
```

### Usage Example

```ts
const projectScopes = defineScopes({
  organizationId: "org_1",
  resourceId: "project_a",
  scopes: {
    project: ["project:read", "project:update"],
  },
});

const catalog = defineScopeCatalog([projectScopes]);

const projectRoles = defineRoles({
  organizationId: "org_1",
  resourceId: "project_a",
  roles: {
    editor: {
      scopes: {
        project: ["project:read", "project:update"],
      },
    },
  },
});

const checker = createScopeChecker({
  catalog,
  roles: [projectRoles],
});

const allowed = checker.can({
  organizationId: "org_1",
  resourceId: "project_a",
  roles: ["editor"],
  scope: "project:update",
});
```

## License

MIT
