# Contributing to the Stubkin OpenAPI spec

Thank you for opening an issue or PR. This repository holds the OpenAPI 3.1 document for the Stubkin API. Because generated clients and the documentation viewer at stubkin.com read `openapi.yaml`, even small changes can ripple — please follow the rules below.

## Ground rules

- **One source of truth.** `openapi.yaml` is canonical. Do not split it.
- **Semantic versioning.** Bump `info.version` per the rules in [`README.md`](./README.md#versioning-policy):
  - `patch` — documentation, descriptions, examples.
  - `minor` — additive only (new endpoints, optional fields, new enum values).
  - `major` — breaking changes. 30-day advance notice required.
- **Changelog every release.** Add a `[x.y.z] — YYYY-MM-DD` block to [`CHANGELOG.md`](./CHANGELOG.md).
- **Brand canon.** The product is the **Stubkin API** (it was the TicketWave API until 18 October 2026). URLs use `https://stubkin.com`. TicketWave HQ Ltd is the company, named only where the legal entity is meant.
- **Keep it in step with stubkin.com.** `openapi.yaml` should match <https://stubkin.com/openapi.yaml> byte for byte; say in the PR if a change needs the app's copy updated too.

## Local checks

```bash
npx --yes @redocly/cli@latest lint openapi.yaml
npx --yes @apidevtools/swagger-cli@latest validate openapi.yaml
```

CI runs both on every PR via [`.github/workflows/validate.yml`](./.github/workflows/validate.yml).

## Filing a spec discrepancy

If the live API behaves differently from the spec, open an issue using the **"Spec discrepancy"** template at [`.github/ISSUE_TEMPLATE/spec-discrepancy.yml`](./.github/ISSUE_TEMPLATE/spec-discrepancy.yml). Include the request, the actual response, and the expected response per the spec.

## Pull request expectations

- Title: imperative mood, scoped (e.g. `feat(v2-rules): add ...`, `chore: ...`, `docs: ...`).
- Description: what changed, why, and any version bump rationale.
- One logical change per PR.
- CI must be green.
- Code-owner review per [`CODEOWNERS`](./.github/CODEOWNERS).

## Code of conduct

Participation is governed by [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md).

## Security

Do not file security issues here. See [`SECURITY.md`](./SECURITY.md) for the private disclosure channel.
