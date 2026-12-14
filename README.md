# Stubkin OpenAPI spec

The OpenAPI 3.1 specification for the **Stubkin API**, the public JSON-over-HTTPS surface served at `https://stubkin.com`. Stubkin was called TicketWave until 18 October 2026; old `access.ticketwavehq.com` addresses redirect to stubkin.com.

The same document is served at <https://stubkin.com/openapi.yaml> and rendered at <https://stubkin.com/developers/api/spec>.

There is no official SDK package. Generate a client from this file with one of the tools below.

---

## About Stubkin

Stubkin is white-label ticketing: event pages and checkout on your own domain. Organiser sign-up is not open yet ([stubkin.com](https://stubkin.com)). It is a product of [TicketWave HQ Ltd](https://dacros.com/about), a UK company (Companies House 17143167).

---

## What it is

A single [`openapi.yaml`](./openapi.yaml) describing two API namespaces:

| Namespace | Purpose | Auth scope | Rate limit |
|---|---|---|---|
| `/api/v1/*` | Read tenant resources — events, ticket tiers, orders. | `plugin:read` (+ optional `plugin:pii` to unmask buyers) | 120 req/min/key |
| `/api/v2/*` | The commerce engine — register resources, write rules, ask for `ALLOW` / `DENY` / `REVIEW`, replay, dispute, override. | `plugin:read` for GETs, `plugin:write` for state changes | 240 req/min/key |

**Current shape (v1.0.2, as stubkin.com serves it):**

- 26 paths
- 37 operations
- 52 component schemas
- 13 tags

All requests use bearer tokens of the form `tw_live_xxxxxxxxxxxxxxxx`, issued in the dashboard at <https://stubkin.com/dashboard/settings/api-keys>. Tenant scoping is enforced server-side on every row — cross-tenant probes resolve to `404`, never `403`, so the surface cannot be used to enumerate other tenants.

---

## How to consume it

Use one of the options below. Nothing is published to npm or any other package registry for this API.

### Swagger Editor / Swagger UI

```bash
# https://editor.swagger.io → File → Import URL
https://raw.githubusercontent.com/TicketWave-IP/openapi-spec/main/openapi.yaml
```

### Postman / Insomnia

`File → Import → Link →` paste the raw URL above. Postman generates a collection with all 37 operations, organised by tag.

### OpenAPI Generator (any language)

```bash
npx @openapitools/openapi-generator-cli generate \
  -i https://raw.githubusercontent.com/TicketWave-IP/openapi-spec/main/openapi.yaml \
  -g typescript-fetch \
  -o ./stubkin-client
```

Swap `-g typescript-fetch` for `python`, `go`, `rust`, `java`, `csharp`, etc. The full generator list is in the [openapi-generator docs](https://openapi-generator.tech/docs/generators).

### Prefer not to vendor it?

You do not have to. The same spec is served at <https://stubkin.com/openapi.yaml>. This file was copied from it byte for byte on 14 December 2026, and both copies then moved to version 1.0.2 together; if the two ever differ, the copy stubkin.com serves describes the live API, and an issue here is welcome.

---

## Versioning policy

This spec follows **semantic versioning** with API-shape rules:

- **Patch** (`1.0.x`) — documentation fixes, example tweaks, description rewording. Wire format unchanged.
- **Minor** (`1.x.0`) — **additive only**. New endpoints, new optional fields on requests, new fields on responses, new enum values. Existing clients keep working.
- **Major** (`x.0.0`) — **breaking**. Renaming a field, removing an endpoint, tightening a type, changing required/optional, narrowing an enum. Announced 30 days in advance on the developer changelog.

The version lives in `info.version` at the top of `openapi.yaml` and is mirrored in [`CHANGELOG.md`](./CHANGELOG.md). Each release is also a GitHub tag (`v1.0.0`, `v1.1.0`, …) so generated clients can pin.

---

## Webhook signatures

Webhook payloads delivered to outbound subscriptions are signed with **HMAC-SHA256**. The signing secret is returned **once** when you create the subscription via `POST /api/v2/subscriptions` and is never re-displayed. The exact header layout, verification algorithm, and replay-window rules are documented at:

<https://stubkin.com/developers>

(They are intentionally out of scope for this OpenAPI document — OpenAPI 3.1's `webhooks` block does not yet describe HMAC verification in a way that round-trips through every generator.)

---

## Reporting issues

Found a discrepancy between the spec and the live API? Open an issue here, or email <developers@ticketwavehq.com>.

---

## License

Apache License 2.0 — see [`LICENSE`](./LICENSE).

The Stubkin API itself is offered under the proprietary [Stubkin terms](https://stubkin.com/terms); this OpenAPI document describing the API is Apache-2.0 so you can vendor, fork, generate clients from, and redistribute it freely.

---

## Organization metadata

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Stubkin",
  "legalName": "TicketWave HQ Ltd",
  "url": "https://stubkin.com",
  "description": "Stubkin is white-label ticketing, with a public REST API for events, orders, and the access-decision engine.",
  "sameAs": [
    "https://github.com/TicketWave-IP"
  ],
  "contactPoint": [
    {
      "@type": "ContactPoint",
      "contactType": "developer support",
      "email": "developers@ticketwavehq.com",
      "url": "https://stubkin.com/developers"
    },
    {
      "@type": "ContactPoint",
      "contactType": "security",
      "email": "security@ticketwavehq.com"
    }
  ]
}
```

