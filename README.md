# Paid OpenAPI

The OpenAPI 3.1 description of the [Paid API](https://docs.paid.ai) (`https://api.paid.ai/v1`).

| Folder     | What it holds                                                                                                         |
| ---------- | --------------------------------------------------------------------------------------------------------------------- |
| `latest/`  | Generally available operations and fields only.                                                                       |
| `preview/` | Everything in `latest/`, and the operations and fields in a public beta. A beta operation needs a `Paid-Beta` header. |

Each folder has the same spec twice, as `openapi.json` and `openapi.yaml`.

## Use it

```sh
curl -L https://docs.paid.ai/openapi.json            # latest
curl -L https://docs.paid.ai/preview/openapi.json    # preview
```

These addresses redirect to the raw files in this repository, so pass `-L` (or your tool's equivalent) to follow the redirect.

## Versions

`info.version` is the newest dated API version, the one `Paid-Version` takes. Each change is tagged `v1-<version>`. A request without a `Paid-Version` header uses the version your account is pinned to, which may be older than this spec. See [Versioning](https://docs.paid.ai/preview/developers/versioning/how-it-works).

Every operation carries `x-paid-stability` (`ga` or `public-beta`), and a beta operation also carries `x-paid-beta`, the `Paid-Beta` value it needs.

## Changes

This repository is generated from Paid's API and updated on every release. Please don't open pull requests against the spec. Report problems at <https://docs.paid.ai> or to your Paid contact.
