# Legacy.Maliev.ContactService

[![PR validation](https://github.com/MALIEV-Co-Ltd/Legacy.Maliev.ContactService/actions/workflows/pr-validation.yml/badge.svg)](https://github.com/MALIEV-Co-Ltd/Legacy.Maliev.ContactService/actions/workflows/pr-validation.yml)
[![Main CI](https://github.com/MALIEV-Co-Ltd/Legacy.Maliev.ContactService/actions/workflows/ci-main.yml/badge.svg)](https://github.com/MALIEV-Co-Ltd/Legacy.Maliev.ContactService/actions/workflows/ci-main.yml)

Temporary .NET 11 compatibility service extracted from `maliev-web`. It preserves
the legacy integer-key `Message` schema and `/Messages` JSON contract while the
new `Maliev.ContactService` is developed independently.

## Architecture

The service uses clean dependency direction: `Api` calls `Application`, domain rules live in
`Domain`, and PostgreSQL/Redis adapters live in `Data`. It depends only on the public
`Legacy.Maliev.ServiceDefaults` and `Legacy.Maliev.CompatibilityContracts` source repositories
during CI and image builds. Compatibility namespaces remain unchanged, so the `/Messages`,
permission, DTO, and JSON contracts are unaffected.

## API endpoints

| Purpose | Method | Route | Access |
| --- | --- | --- | --- |
| Legacy contact-message list | `GET` | `/Messages` | `legacy-contact.messages.read` |
| Legacy contact-message lookup | `GET` | `/Messages/{messageId}` | `legacy-contact.messages.read` |
| Legacy contact-message create | `POST` | `/Messages` | `legacy-contact.messages.create` |
| Legacy contact-message update | `PUT` | `/Messages/{messageId}` | `legacy-contact.messages.update` |
| Legacy contact-message delete | `DELETE` | `/Messages/{messageId}` | `legacy-contact.messages.delete` |
| Scalar UI | `GET` | `/messages/scalar` | Anonymous |

## Runtime boundaries

- Legacy route: `/Messages`
- Scalar: `/messages/scalar`
- PostgreSQL database: `Message` on `legacy-postgres-main`
- Redis key prefix: `legacy:contact:`
- Contact-message listing and CRUD are authenticated and require their granular
  `legacy-contact.messages.*` permissions, including read permission for listing.

This service does not modify the SQL Server source. PostgreSQL promotion requires
the artifact-backed parity and cutover gates tracked in `MALIEV-Co-Ltd/maliev-web`.

Deployment is intentionally validation-only until a dedicated
`legacy-maliev-contact` Workload Identity Federation provider and
`maliev-gitops/3-apps/_legacy-contact-service` manifest path exist. The existing
`maliev-contact-service` GitOps path belongs to the new implementation and must
not be overwritten by this legacy compatibility service.

## Validate

Install the .NET 11 SDK before running these commands.

```powershell
dotnet restore
dotnet build --no-restore
dotnet test --no-build
dotnet format Legacy.Maliev.ContactService.slnx --verify-no-changes --no-restore
dotnet list package --vulnerable --include-transitive
```


## Actual external scaffold proof

`Legacy.Maliev.ContactService.Data/ScaffoldContext.ps1` generates a distinct
Message preview in a new external directory using the named connection and
prebuilt Release graph. The API's private Design reference defaults off and
is enabled only for isolated tooling builds. The hosted regression reuses the
disposable PostgreSQL fixture; see `docs/contact-actual-scaffold-proof-20261006.md`
for scope and pending validation.
