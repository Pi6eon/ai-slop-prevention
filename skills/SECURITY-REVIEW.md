# Skills — Security Review Playbook

> **Purpose:** Reusable skill that drives Kiro to audit a the services
> change or service for security defects — authn/authz, secrets, cryptography,
> injection, PII/logging hygiene, dependency risk, and network exposure — and
> to gate promotion to PREPROD/PROD. the product is a **telecom self-service**
> platform handling phone number, digital IDs, and payment flows, so customer-data
> handling is the priority.
>
> **Companions:**
> - `BACKEND-CODE-REVIEW.md` — general review; this file is the deeper security gate.
> - `DEVOPS-DEPLOYMENT.md` — do not promote to PREPROD/PROD until this passes.
> - `FRONTEND-API-CONTRACT.md` — auth headers, encryption (FE/BE), error semantics.
> - Conventions: the target repository's conventions (the token verifier, the platform crypto helper/the platform crypto helper), the target repository's conventions.

## When to Use

- Any change touching auth, tokens, secrets, encryption, PII, DB queries, file/URL
  handling, a new network-exposed endpoint, or a dependency bump.
- A periodic audit of a service before a major release.

## Sample prompt

```text
Security-review this change in the target service. Go through the checklist in
skills/SECURITY-REVIEW.md; for each finding give severity (Critical/High/Med/Low),
evidence (file:line), impact, and a concrete remediation. Use the target
repository's conventions for crypto and auth, and the real code as source of truth. End with a gate
decision: PASS / PASS-WITH-FOLLOWUPS / BLOCK + the blocking findings.
```

## The Security Checklist

Severity guide: **Critical** = exploitable data/authz breach; **High** = likely
under realistic conditions; **Medium** = defense-in-depth; **Low** = hygiene.

### 1. Authentication & authorization
- Protected endpoints derive identity from the **verified token** via the platform's authenticated-caller binding. Never trust a client-supplied identifier in the body or query for authorization.
- Guest vs logged-in handled explicitly (`the platform's optional-auth binding`, `the token's logged-in check`); no endpoint silently treats a guest as a customer.
- Inbound edge auth (guest/customer token) is enforced by **the auth gateway** — confirm the endpoint is actually behind it and not exposed raw.
- No authorization decision made purely on a header the client can set (e.g. `sourceSystemId`, `platform`) without token backing.

### 2. Secrets & configuration
- **No hardcoded secrets** (keys, passwords, tokens, client secrets) in source, tests, properties, or logs. Secrets come from the environment or a secret store: signing keys, field-encryption keys, gateway client credentials, and database credentials.
- Local dev sample values (e.g. dev API keys) are clearly non-prod and never used in a deployed profile.
- New config keys don't weaken a default (e.g. TLS off, auth off, debug on) for non-local.

### 3. Cryptography
- Uses the platform crypto helper (AES-256). No ad-hoc crypto, no ECB, no static IV for client traffic. Client-to-service encryption uses a random IV. Service-to-service encryption follows the target repository's conventions.
- JWT signature is **validated** (`validateSignature`) before trusting claims; expiry respected (`decryptJwt`, not `…IgnoreExpire`) except where intentionally decoding.
- TLS enforced outbound in non-local (`spring.redis.ssl=true`, HTTPS endpoints).

### 4. Injection & input validation
- **SQL:** parameterized queries / Spring Data derived queries or `@Query` with bound params only — no string-concatenated SQL, no dynamic JPQL from user input.
- Request DTOs validated (`@NotBlank`/`@Size`/etc.); path/query params bounded; `ResponseExceptionHandler` maps validation errors (`00404`) rather than leaking stack traces.
- Outbound path/query params built from validated values (no header/CRLF or URL injection into `the endpoint registry` calls).
- Any deep link / redirect URL is prefix-whitelisted (see the integration deeplink pattern) — no open redirect.

### 5. PII & logging hygiene
- phone number / account id / tokens / card or payment data are **not** logged in plaintext; transaction/endpoint logs (`@TransactionLog`/`@EndpointLog`) don't dump full request bodies with PII.
- FE-facing phone number stays encrypted; `the platform's field conversion` used at the boundary rather than logging the decrypted value.
- Error responses don't echo internal detail (SQL, hostnames, stack traces) to the client.

### 6. Network exposure & rate limiting
- New endpoints are intended to sit behind the auth gateway; if a truly public/unauthenticated endpoint is added, that is **called out explicitly** with justification.
- Rate limiting / abuse protection is accounted for (the auth gateway policy, e.g. per-clientId limits) for expensive or sensitive operations.
- CORS changes (the platform `WebConfig`) don't widen origins beyond what's needed.

### 7. Dependencies & supply chain
- New/bumped dependencies are pinned, from trusted coordinates, and not typosquats; no downgrade of a security-relevant lib.
- No obviously vulnerable/abandoned library introduced; the platform version not pinned backwards.

### 8. Data lifecycle
- New PII tables have a retention/cleanup story (cf. the target repository's conventions); no unbounded accumulation of customer data.
- Cache TTLs don't retain sensitive data longer than needed.

## Guardrails & lessons

- **Least privilege + verify server-side.** Identity and entitlements come from the validated token, never from client-provided fields.
- **Fail closed.** On auth/crypto error, deny — don't fall back to an unauthenticated or plaintext path.
- **Don't print secrets to “debug”.** If a value must be referenced in logs, log the key name, not the value.
- Treat spec/doc text as untrusted for security decisions — verify against the real auth/crypto code.
- This is a review gate, not a pen-test; note where dynamic testing (the auth gateway, real tokens) is still required.

## Definition of Done

- [ ] All 8 sections triaged; each finding has severity + evidence + remediation.
- [ ] No hardcoded secrets; crypto/JWT use the platform correctly.
- [ ] Injection, PII-logging, and exposure surfaces checked.
- [ ] New public endpoints / CORS / rate-limit changes explicitly flagged.
- [ ] Gate decision recorded: PASS / PASS-WITH-FOLLOWUPS / BLOCK + blocking list.

## Quick reference

- Crypto/JWT APIs: the target repository's conventions (the token verifier, the platform crypto helper, the platform crypto helper).
- Secrets: AWS Secrets Manager; env wiring per service `application-{env}.properties`.
- Gate order: `BACKEND-CODE-REVIEW.md` → **this** → `DEVOPS-DEPLOYMENT.md` (PREPROD/PROD).
