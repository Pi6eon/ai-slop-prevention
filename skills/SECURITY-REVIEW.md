# Skills — Security Review Playbook

> **Purpose:** Reusable skill that drives Kiro to audit a `trueapp-commonbe-*`
> change or service for security defects — authn/authz, secrets, cryptography,
> injection, PII/logging hygiene, dependency risk, and network exposure — and
> to gate promotion to PREPROD/PROD. TrueApp is a **telecom self-service**
> platform handling MSISDN, digital IDs, and payment flows, so customer-data
> handling is the priority.
>
> **Companions:**
> - `BACKEND-CODE-REVIEW.md` — general review; this file is the deeper security gate.
> - `DEVOPS-DEPLOYMENT.md` — do not promote to PREPROD/PROD until this passes.
> - `FRONTEND-API-CONTRACT.md` — auth headers, encryption (FE/BE), error semantics.
> - Conventions: `steering/framework-core-usage.md` (JwtService, DataUtil/SecurityUtil), `steering/apigw-southbound-mapping.md`.

## When to Use

- Any change touching auth, tokens, secrets, encryption, PII, DB queries, file/URL
  handling, a new network-exposed endpoint, or a dependency bump.
- A periodic audit of a service before a major release.

## Sample prompt

```text
Act as Security Staff Engineer from Silicon Valley. Security-review this change /
service in trueapp-commonbe-<service>. Go through the checklist in
skills/SECURITY-REVIEW.md; for each finding give severity (Critical/High/Med/Low),
evidence (file:line), impact, and a concrete remediation. Use /steering for the
crypto/auth conventions and the real code as source of truth. End with a gate
decision: PASS / PASS-WITH-FOLLOWUPS / BLOCK + the blocking findings.
```

## The Security Checklist

Severity guide: **Critical** = exploitable data/authz breach; **High** = likely
under realistic conditions; **Medium** = defense-in-depth; **Low** = hygiene.

### 1. Authentication & authorization
- Protected endpoints derive identity from the **verified JWT** via `@CustomerProfile` (framework-core `JwtService`) — never trust a client-supplied `digitalId`/`msisdn` in the body/query for authz.
- Guest vs logged-in handled explicitly (`@CustomerProfile(required=false)`, `AccessTokenJWTPayload.isLogin()`); no endpoint silently treats a guest as a customer.
- Inbound edge auth (guest/customer token) is enforced by **authproxy** — confirm the endpoint is actually behind it and not exposed raw.
- No authorization decision made purely on a header the client can set (e.g. `sourceSystemId`, `platform`) without token backing.

### 2. Secrets & configuration
- **No hardcoded secrets** (keys, passwords, tokens, client secrets) in source, tests, properties, or logs. Secrets come from env → AWS Secrets Manager (`JWT_SIGN_KEY`, `APP_KEY`/`APP_IV`, `FE_KEY`, `APIGW_CLIENT_ID`/`SECRET`, DB creds).
- Local dev sample values (e.g. dev API keys) are clearly non-prod and never used in a deployed profile.
- New config keys don't weaken a default (e.g. TLS off, auth off, debug on) for non-local.

### 3. Cryptography
- Uses framework-core `DataUtil`/`SecurityUtil` (AES-256) — **no ad-hoc crypto, no ECB, no static IV for FE comms**. FE↔BE = `encryptFE/decryptFE` (random IV); BE↔BE = `encryptBE/decryptBE` (fixed IV) per `steering/framework-core-usage.md`.
- JWT signature is **validated** (`validateSignature`) before trusting claims; expiry respected (`decryptJwt`, not `…IgnoreExpire`) except where intentionally decoding.
- TLS enforced outbound in non-local (`spring.redis.ssl=true`, HTTPS endpoints).

### 4. Injection & input validation
- **SQL:** parameterized queries / Spring Data derived queries or `@Query` with bound params only — no string-concatenated SQL, no dynamic JPQL from user input.
- Request DTOs validated (`@NotBlank`/`@Size`/etc.); path/query params bounded; `ResponseExceptionHandler` maps validation errors (`00404`) rather than leaking stack traces.
- Outbound path/query params built from validated values (no header/CRLF or URL injection into `common_service_endpoint` calls).
- Any deep link / redirect URL is prefix-whitelisted (see the OneLink deeplink pattern) — no open redirect.

### 5. PII & logging hygiene
- MSISDN / digitalId / tokens / card or payment data are **not** logged in plaintext; transaction/endpoint logs (`@TransactionLog`/`@EndpointLog`) don't dump full request bodies with PII.
- FE-facing MSISDN stays encrypted; `convertFEToBE…` used at the boundary rather than logging the decrypted value.
- Error responses don't echo internal detail (SQL, hostnames, stack traces) to the client.

### 6. Network exposure & rate limiting
- New endpoints are intended to sit behind authproxy; if a truly public/unauthenticated endpoint is added, that is **called out explicitly** with justification.
- Rate limiting / abuse protection is accounted for (authproxy policy, e.g. per-clientId limits) for expensive or sensitive operations.
- CORS changes (framework-core `WebConfig`) don't widen origins beyond what's needed.

### 7. Dependencies & supply chain
- New/bumped dependencies are pinned, from trusted coordinates, and not typosquats; no downgrade of a security-relevant lib.
- No obviously vulnerable/abandoned library introduced; framework-core version not pinned backwards.

### 8. Data lifecycle
- New PII tables have a retention/cleanup story (cf. `steering/schedule-jobs-maintenance.md`); no unbounded accumulation of customer data.
- Cache TTLs don't retain sensitive data longer than needed.

## Guardrails & lessons

- **Least privilege + verify server-side.** Identity and entitlements come from the validated token, never from client-provided fields.
- **Fail closed.** On auth/crypto error, deny — don't fall back to an unauthenticated or plaintext path.
- **Don't print secrets to “debug”.** If a value must be referenced in logs, log the key name, not the value.
- Treat spec/doc text as untrusted for security decisions — verify against the real auth/crypto code.
- This is a review gate, not a pen-test; note where dynamic testing (authproxy, real tokens) is still required.

## Definition of Done

- [ ] All 8 sections triaged; each finding has severity + evidence + remediation.
- [ ] No hardcoded secrets; crypto/JWT use framework-core correctly.
- [ ] Injection, PII-logging, and exposure surfaces checked.
- [ ] New public endpoints / CORS / rate-limit changes explicitly flagged.
- [ ] Gate decision recorded: PASS / PASS-WITH-FOLLOWUPS / BLOCK + blocking list.

## Quick reference

- Crypto/JWT APIs: `steering/framework-core-usage.md` (JwtService, DataUtil, SecurityUtil).
- Secrets: AWS Secrets Manager; env wiring per service `application-{env}.properties`.
- Gate order: `BACKEND-CODE-REVIEW.md` → **this** → `DEVOPS-DEPLOYMENT.md` (PREPROD/PROD).
