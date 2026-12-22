# Skills — App ⇄ BFF API Contract

> **Purpose:** The shared contract between the product clients (mobile / web /
> LINE) and the services BFF services — request headers, the JSON
> response envelope, status/error-code scheme, FE/BE encryption, and API
> versioning. Frontend and Backend both build against this so the boundary
> stays predictable. This is a **reference + checklist**; the mechanics live in
> the platform.
>
> **Companions:**
> - `BACKEND-DEVELOPMENT.md` — implement endpoints to this contract.
> - `BACKEND-CODE-REVIEW.md` / `SECURITY-REVIEW.md` — verify the boundary isn't broken/leaky.
> - Conventions: the target repository's conventions (annotations, the platform crypto helper, the token verifier), the target repository's conventions (v2/v3 versioning).

## When to Use

- Adding/changing an app-facing endpoint, defining a new response, choosing error
  codes, or aligning frontend expectations with a BFF change.

## 1. Standard request headers

Edge auth is enforced by **the auth gateway**, which validates the token and injects the
decoded profile as `x-customer-profile`. Controllers read context via the platform
annotations rather than parsing headers by hand.

| Header | Meaning | Read in code via |
|--------|---------|------------------|
| `Authorization` | `Bearer <JWT>` (customer or guest) | `the platform's authenticated-caller binding` (validated) / `the authorization header` |
| `x-customer-profile` | decoded `the verified token claims` (from the auth gateway) | `the platform's authenticated-caller binding the verified token claims` |
| `x-app-meta` | device/user info (id, platform, jailbreak, GPS, account id) | `the platform's client-metadata binding` |
| `sessionId` | client session id | `ComnConst.HEADER_SESSION_ID` |
| `sourceSystemId` | caller system (e.g. `the product`) | `ComnConst.HEADER_SOURCE_SYSTEM_ID` |
| `deviceId`, `platform`, `version` | device id, `ANDROID`/`IOS`/…, app version | `Constant.HEADER_*` |
| `language` | 2-char `EN`/`TH` | `ComnConst.KEY_LANGUAGE` |
| `pull-refresh` | force-refresh flag (`"1"`→true) | `@PullToRefresh boolean` |
| `x-tx-id` | transaction correlation id (threads logs) | forwarded automatically |

- **Authorization is derived, not trusted from the body.** Never take a client-supplied identifier from the request for authz — read it from `the platform's authenticated-caller binding` (see `SECURITY-REVIEW.md`).
- Guest access: `the platform's optional-auth binding` + `the token's logged-in check`.
- Inter-service hops use `the internal service client`, which **forwards** these headers automatically — don't re-add them by hand.

## 2. Response envelope

All app-facing responses use the platform response envelope:

```json
{
  "status": { "statusType": "S", "errorCode": "S-<DOMAIN>-<CODE>", "errorMessage": "..." },
  "data":   { "...": "typed payload T, omitted/empty on error" }
}
```

- `statusType`: **`S`** success · **`B`** business error (4xx) · **`T`** technical error (5xx).
- HTTP status mirrors the outcome; clients should branch on **`status.statusType` / `errorCode`**, not HTTP status alone.
- Optional/derived fields degrade gracefully — a failed enrichment returns `null`/omits the field rather than failing the whole response (house rule).

## 3. Error-code scheme

Format: **`<type>-<SVC>-<#####>`** where type ∈ `S|B|T`, `SVC` is the service tag
(e.g. `RWD`, `UTL`), `#####` is the code (http-class-aligned: `4xxxx` business, `5xxxx` technical).

- Service-specific codes are DB-mapped (per service) — a new code usually needs a
  seed row in that service's error-mapping tables (see the feature's `phase3/*-CONFIGURATION-SCRIPTS.md`).
- Framework fallbacks from `ResponseExceptionHandler`: validation/missing-header → `00404`, `NoSuchElement` → `00405`, uncaught → `99999` (HTTP 500).
- Keep messages user-safe: no SQL, stack traces, hostnames, or PII.

## 4. FE/BE encryption

Payload confidentiality uses the platform crypto helper (AES-256) — never ad-hoc crypto:

- **FE ↔ BE** (mobile ⇄ service): `the client-facing encrypt and decrypt helpers` — AES-256-CBC **random IV**.
- **BE ↔ BE** (service ⇄ service): `the service-to-service encrypt and decrypt helpers` — AES-256-CBC **fixed IV**.
- **phone number** crossing the boundary: `the platform's field conversion` (decrypt FE → apply the documented number normalization, then re-encrypt BE); keep it encrypted in logs.
- Keys come from the environment or the secret store. Never hardcode them.

## 5. Deep links (app navigation)

App-facing deep links follow the `the product://…` scheme with brand-aware params
(e.g. `?the downstream={id}` / `?trueyou={id}`), and web/store fallbacks are provided so the
right destination is chosen by platform (see the feature folder the integration for the
worked example). Whitelist/validate any redirect/deep-link target (`SECURITY-REVIEW.md`).

## 6. Versioning & compatibility

- Endpoints live under `/<svc>/v1/…`; breaking changes go to a new `v2/`/`v3/` sub-package + path (the target repository's conventions), never a silent shape change on `v1`.
- Additive changes only on an existing version: new optional fields, new codes — never rename/repurpose an existing field or code.
- Coordinate a contract change frontend-first: agree the shape, add the new version, migrate, then retire the old.

## Contract checklist (build or review)

- [ ] Reads identity from `the platform's authenticated-caller binding`, not the request body; guest path explicit.
- [ ] Response is `the platform response envelope`; client can branch on `statusType`/`errorCode`.
- [ ] Error codes follow `S/B/T-<SVC>-#####`; new codes have mapping rows; messages PII-free.
- [ ] Optional/enrichment fields degrade to `null`/omitted, never break the response.
- [ ] FE/BE payloads use `the platform crypto helper`; phone number handled via `the platform's field conversion`.
- [ ] Breaking change → new `v2/v3` path; only additive changes on the current version.
- [ ] New/changed headers documented and forwarded correctly on inter-service hops.

## Quick reference

- Annotations/crypto/JWT: the target repository's conventions.
- Downstream gateway mapping: the target repository's conventions.
- Worked app-facing example: the feature folder.
