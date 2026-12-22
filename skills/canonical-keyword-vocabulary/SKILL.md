---
name: canonical-keyword-vocabulary
description: Canonical Keyword Vocabulary v1.1 for naming APIs, services, repositories, database operations, queue/worker jobs, function names, and AI-generated code. Defines the approved tokens, their grammatical slots, the kebab-case identifier grammar, connector semantics, and naming rules NAM-001 to NAM-017. Make sure to use this skill whenever the user asks to name, rename, review, validate, generate, or convert an operation, endpoint, handler, job, or method (e.g. "search-and-decrypt-child-for-update-parent", "soft-delete-item", "batch-create-items"), asks whether a name is valid, wants kebab-case converted to camelCase, or is building a naming linter or validator, even if they don't mention "vocabulary" or "convention".
---

# Canonical Keyword Vocabulary v1.1

A deterministic, machine-readable vocabulary for naming operations. Use it to generate new identifiers, validate existing ones, and convert between kebab-case identifiers and camelCase code symbols.

The vocabulary holds **119 atomic tokens** and **4 registered compound lexemes**. It covers generic tokens only. Domain nouns (`user`, `order`, `customer`) are out of scope (NAM-015).

## How to use this skill

1. **Generating a name:** pick tokens by slot, in grammar order, and check them against the rules below.
2. **Validating a name:** tokenize with the longest-match procedure, assign slots, check the grammar, then check the NAM rules. Report the first violated rule and a corrected name.
3. **Converting:** apply the casing rules at the end of this file.
4. **Unknown token:** don't invent it silently. Say it isn't in the vocabulary and propose either an existing token or a registry addition.

## Grammar

```
identifier   = MODE* PRE-VARIANT? action-chain POST-VARIANT? SHAPE* TARGET* SCOPE? QUALIFIER*
action-chain = ACTION ( "and" ACTION )*
QUALIFIER    = ( "by" | "from" | "to" | "with" | "without" | "in" ) TARGET+
             | "for" action-chain SCOPE?
```

Rules of the grammar:
- A token is valid only in its registered slot(s).
- MODE tokens are ordered: at most one of {`synchronous`, `async`}, then at most one of {`queue`, `batch`, `bulk`, `debounce`, `chunk`, `stream`}. The remaining MODE tokens may follow in any order.
- `full`, `partial`, `hard`, `soft` are **pre-variants** and come before the action (`hard-delete-item`).
- `only` is a **post-variant** and comes after the action chain (`read-only-parent`). It restricts the operation to the scope that follows.
- `and` joins two actions that share the trailing target, scope and qualifier. In `search-and-decrypt-child`, both actions apply to `child`.
- `for <action-chain> [scope]` is a purpose qualifier: it names the operation the result is intended for. This is what separates the action chain `search-and-decrypt` from the qualifier `for-update-parent`.

### Worked parse

`async-queue-search-and-decrypt-child-for-update-parent`

| Part | Slot |
|---|---|
| `async`, `queue` | MODE, MODE |
| `search-and-decrypt` | action-chain |
| `child` | SCOPE |
| `for-update-parent` | QUALIFIER (`for` + action-chain `update` + SCOPE `parent`) |

## Token registry

### Slots

| Slot | Tokens |
|---|---|
| MODE | synchronous, async, queue, batch, bulk, debounce, chunk, stream, parallel, sequential, background, throttle, cache, retry, schedule |
| PRE-VARIANT | full, partial, hard, soft |
| ACTION | create, read, get, list, update, upsert, delete, search, upload, download, import, export, toggle, consume, produce, record, audit, sign, verify, encrypt, decrypt, hash, mask, redact, rotate, authorize, lock, unlock, enable, disable, activate, deactivate, publish, unpublish, archive, restore, copy, move, merge, replace, validate, count, exists |
| POST-VARIANT | only |
| SHAPE | sort, filter, group, distinct, limit, offset, cursor, page, range, first, last, latest, top, all, selected, single, multiple |
| TARGET (noun) | files, images, preview, thumbnail, data, fields, value, text, status, body, metadata, version, history, attachments, item, document, template, log, tag, comment, event, signature, id |
| SCOPE | parent, child, root, nested, sibling, related, tree |
| CONNECTOR | and, by, from, to, for, with, without, in, of |

### Registered compound lexemes

Compounds are matched whole and win over their atomic parts. Inside a compound, the parts lose their individual roles (so the `record` in `audit-record` does not violate NAM-011).

| Compound | Slot | Meaning |
|---|---|---|
| `audit-record` | TARGET | Persisted audit evidence |
| `log-entry` | TARGET | One stored log event |
| `full-text-search` | ACTION | Full-text search |
| `partial-text-search` | ACTION | Partial-text search |

`signature` is an atomic noun, not a compound.

### Registered slot exceptions

- `batch`, `bulk`, `cache` are MODE only. They are not allowed as nouns.
- `tag`, `comment`, `log` are noun only. The matching verbs are `create` or `record`.
- `status` is TARGET only.
- `record` is a verb only. `item` is the generic data-row noun.
- `audit` is a verb only. `sign` is a verb only. `signature` is a noun only.

## Semantic distinctions

All keywords stay valid, and none are deprecated. Similar words have distinct meanings and must not be used interchangeably (NAM-003).

| Keywords | Distinction |
|---|---|
| get / list / read | `get`: retrieve one resource by identifier. `list`: retrieve a collection. `read`: consume content (a file or stream). |
| batch / bulk / multiple | `batch`: grouped execution of a defined set of operations. `bulk`: volume-optimized execution of large data. `multiple`: cardinality. |
| enable / activate | `enable`: capability availability. `activate`: lifecycle transition. |
| disable / deactivate | `disable`: capability unavailability. `deactivate`: lifecycle transition. |
| mask / redact | `mask`: obscure information in display. `redact`: remove sensitive information. |
| version / history | `version`: a specific revision. `history`: a chronological collection. |
| latest / last | `latest`: most recent by a defined recency ordering. `last`: final in an explicit sequence. |
| lock / unlock | Access control. This is separate from `enable`/`disable` (capability) and `activate`/`deactivate` (lifecycle). |
| publish / archive / restore | Lifecycle state changes (NAM-009). |

## Connectors

| Connector | Class | Meaning | Example |
|---|---|---|---|
| `by` | Primary | Selection criterion | `search-by-id` |
| `from` | Primary | Source | `import-data-from-files` |
| `to` | Primary | Destination | `export-data-to-files` |
| `for` | Secondary | Purpose or intended target (takes an action chain) | `read-for-update` |
| `with` | Secondary | Accompanying attributes or resources | `toggle-status-with-body` |
| `without` | Secondary | Explicit exclusion | |
| `in` | Secondary | Containment or membership | |
| `and` | Secondary | Composition of two actions | `search-and-decrypt` |
| `of` | Restricted | Ownership or association; prefer a direct noun form | use `get-user-roles`, not `get-roles-of-user` |

All connectors are reserved words and cannot be used as target names. Exceptions need a registry entry with an owner and a reason.

**`and` does not imply** transactionality, atomicity, rollback, an execution order, or a shared execution context. Define those separately in an explicit contract.

## Naming rules

| ID | Requirement |
|---|---|
| NAM-001 | Identifiers MUST contain at least one approved action. |
| NAM-002 | Generic data targets MUST use approved nouns. |
| NAM-003 | Semantically distinct keywords MUST NOT be treated as interchangeable synonyms. |
| NAM-004 | Connectors MUST express explicitly defined relationships. |
| NAM-005 | Unnecessary connectors SHOULD be omitted. |
| NAM-006 | Identifiers MUST follow the canonical grammar. |
| NAM-007 | Identifiers MUST use kebab-case; code symbols MUST use camelCase. |
| NAM-008 | Ambiguous keywords MUST have one canonical grammatical role or a registered exception. |
| NAM-009 | Lifecycle transitions MUST be distinguished from capability controls. |
| NAM-010 | Masking, redaction, signing and verification MUST retain distinct semantics. |
| NAM-011 | `record` MUST be used as a verb; `item` MUST represent a generic data entity. |
| NAM-012 | Compound nouns MUST be explicitly registered. |
| NAM-013 | `and` MUST join two actions that share the trailing target, scope and qualifier. |
| NAM-014 | Execution modifiers MUST precede the action chain. |
| NAM-015 | Domain-specific nouns MUST NOT appear in the generic vocabulary. |
| NAM-016 | `id` MUST be recognized as a generic identifier qualifier. |
| NAM-017 | Identifier-to-code-symbol conversion MUST preserve token boundaries and semantics. |

## Tokenizing and validating

Use a longest-match tokenizer:

1. Split the identifier on hyphens.
2. Greedily match registered compound lexemes first (`audit-record`, `log-entry`, `full-text-search`, `partial-text-search`). They win over atomic tokens.
3. Match the remaining atomic tokens. Any unknown token is a registry gap. Report it, and don't guess a slot.
4. Assign slots and check the grammar.
5. Check the NAM rules, and stop at the first failure.
6. Report the result as: valid, or the violated rule ID, why, and a corrected name.

When validating a whole list, summarize failures in two groups: **registry gaps** (unknown tokens) and **naming inconsistencies** (grammar or rule violations). Don't assume a failure is a bad name. It may be a gap in the registry.

## Examples

**Valid**
- `hard-delete-item`
- `batch-create-item`
- `get-latest-version`
- `search-by-id`
- `export-data-to-files`
- `read-only-parent`
- `toggle-status-with-body`
- `upload-and-encrypt-data-fields-value`
- `read-for-delete`
- `async-search-and-decrypt-parent-for-upsert-child`

**Invalid**

| Identifier | Violation |
|---|---|
| `soft-delete-record` | NAM-011: `record` is verb-only (use `soft-delete-item`) |
| `get-roles-of-user` | NAM-005: `of` is restricted (use `get-user-roles`) |
| `batch-cache` | No action. `batch` and `cache` are MODE only. |
| `create-and-parent` | NAM-013: `and` must join two actions |
| `delete-hard-item` | Wrong slot: `hard` is a pre-variant |
| `getUser-by-id` | NAM-007: mixed casing |
| `export-users-to-file` | NAM-015: `users` is a domain noun |

## Conversion between kebab-case and camelCase

- Join the tokens and capitalize each token after the first: `search-and-decrypt-child` → `searchAndDecryptChild`.
- Treat registered compounds as single units: `audit-record` → `auditRecord`, `log-entry` → `logEntry`.
- Write `id` as `Id`, never `ID`: `search-by-id` → `searchById`.
- To convert back, split on capital letters and run the same tokenizer, so that kebab → camel → kebab is lossless (NAM-017).

## Output formats on request

When asked, this vocabulary can be emitted as a JSON registry (token, slot, status, compound flag), a TypeScript enum, a regex or parser for the grammar, or a validator script that checks NAM-001 to NAM-017 against a list of identifiers.
