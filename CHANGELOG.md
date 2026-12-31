# Changelog

## Unreleased

### Changed

- `crossplane-runtime/v2` v2.5.0 -> v2.5.1. `crossplane/apis/v2` stays on v2.6.0-rc.0, as released in 1.2.0.
- Libraries: Kubernetes libraries 0.37.4, grpc 1.86.0, OpenTelemetry 1.48.0, mergo 1.1.0, afero 1.16.1, x/tools 0.54.0.
- Tooling and base image: Go 1.27.5, OpenTofu 1.13.14, golangci-lint 2.16.0, Buildx 0.39.1, Alpine 3.25.1.
- `build/` synced with crossplane/build 748c24dd; Crossplane CLI 2.5.1, Crossplane 2.5.0 and kind 0.33.0 for end-to-end tests.
- Pinned GitHub Actions updated; `golangci-lint-action` v10.0.0 is a major bump.

## 1.2.0 - 2026-12-31

### Changed

- Terraform provider `supabase/supabase` 1.11.1 -> 1.13.0 (`Makefile`, publish workflow, schema and CRD regeneration). No CRD field was removed or retyped, and no managed resource was added.
- `Project`: `databasePasswordSecretRef` is no longer required by CRD validation, because the Terraform provider now accepts either it or `databasePasswordWoSecretRef`. When creating a project, set exactly one of the two; a missing password is now reported by the reconcile instead of being rejected at admission.
- Longer default Terraform timeouts upstream for project, branch, settings and third-party auth operations.
- Dependencies, as merged to `main` since v1.1.1:
  - `crossplane-runtime` 2.4.3 -> 2.5.0
  - `crossplane/apis` 2.4.3 -> 2.6.0-rc.0
  - `k8s.io` libraries 0.37.2 -> 0.37.3
  - `afero` 1.15.0 -> 1.16.0
  - Base image `alpine` 3.23.3 -> 3.24.4, now pinned by digest

### Added

- `Project`: `databasePasswordWoSecretRef` with `databasePasswordWoVersion` (write-only password, kept out of Terraform state) and `forceDestroy`.
- `Function`: `verifyJwt`.
- `Apikey`: `type` (`secret` or `publishable`).

### Deprecated

- `Branch`: `database.password` and `database.jwtSecret` are deprecated by the Terraform provider and will be removed in a future major version. The replacement is a Terraform ephemeral resource, which this provider does not expose.

### Upstream behavior changes to review

- `Project`: a change to `region` or `organizationId` now requires replacement. Upjet blocks the replacement, so the resource reports an error instead of being updated.
- `Project`: `legacyApiKeysEnabled: false` is rejected when creating a project.
- `Project` and `Branch`: unknown regions are rejected at plan time.
- `FunctionSecrets`: duplicate secret names in `secrets` are rejected at plan time.
- `Settings`: a `network` block now requires `restrictions` (use `[]` for none) and rejects duplicate CIDRs or CIDRs with host bits set.
- `Apikey`: `name` must be 4 to 64 lowercase letters, digits or underscores, and not `anon` or `service_role`. Changing `type` requires replacement.

## 1.0.1 - 2026-11-10

### Fixed

- `supabase_project` (and every other Plugin Framework resource) can be created again from a managed resource with no external name. The synthetic Terraform state that Upjet builds for a never-created resource carries `id=""`; the Plugin Framework Supabase provider keeps such an instance on refresh, so Upjet reported a phantom `Ready=True` without ever calling Create (or, with a project list response, failed the refresh with `cannot unmarshal array`). The workspace file system now drops a `terraform.tfstate` whose instances all have an empty `id`, so the refresh starts from an empty state, Upjet sees the resource as absent and Terraform apply creates it, after which the external name is recorded from the new `id`. Adoption of existing projects through the `crossplane.io/external-name` annotation is unchanged.

### Removed

- `patches/apply.sh` and the `vendor.patch` hook: the patch targeted a `vendor/` directory that is never built from, so it had no effect.

## 1.0.0 - 2026-10-29

First stable release. All Wildbit providers move to 1.x together.

### Breaking changes

- Upjet moved from the `wildbitca/upjet` fork to upstream `crossplane/upjet` v2.5.1 and crossplane-runtime to v2.4.0. Go consumers importing `apis/*/v1beta1` must switch to the `ProviderConfig` / `ProviderConfigUsage` types backed by `github.com/crossplane/crossplane/apis/v2/core/v2`.
- All CRDs were regenerated with controller-tools v0.20.0 (new `status.lastHandledReconcileAt`); managed-resource schemas for the cluster and namespaced scopes changed accordingly.
- Requires a Crossplane v2 control plane.

### Migration

- Upgrade Crossplane to v2 first, then update the `Provider` packages (family and every installed sub-provider) to `v1.0.0` together so the shared `ProviderConfig` CRDs stay consistent.
- Re-apply any manifests that pin CRD fields from the previous version; existing managed resources keep their external names and need no manual changes.
- Review `legacy_api_keys_enabled` on `Project`: it is now flagged deprecated by the Terraform provider.

### Changed

- Upjet moved from the `wildbitca/upjet` fork (v2.2.2) to upstream `crossplane/upjet` v2.5.1; the `replace` directive is gone.
- crossplane-runtime v2.1.0 -> v2.4.0; common APIs now come from `github.com/crossplane/crossplane/apis/v2/core/v2` (`ProviderConfig` and `ProviderConfigUsage` types in `apis/*/v1beta1`).
- Go 1.26.8, controller-tools v0.20.0, Kubernetes libraries v0.35, controller-runtime v0.23.
- OpenTofu 1.11.5 -> 1.13.2 (Makefile, publish workflow, schema regeneration).
- All CRDs regenerated: new `status.lastHandledReconcileAt` field; `controller-gen` annotation bumped to v0.20.0.
- `config/schema.json` regenerated with OpenTofu 1.13.2; `supabase_project.legacy_api_keys_enabled` now carries a deprecation message.

### Added

- Conversion webhook registration (`SetupWebhookWithManager`) for `ProviderConfig` and generated resources, wired in the provider entrypoint when `--certs-dir` is set.
- Unit test covering provider construction for both scopes.

### Notes

- The Supabase Terraform provider stays at v1.11.0 (already the latest release): no new, removed or renamed resources or data sources.
- The `patches/apply.sh` vendor patch (empty Terraform ID guard) is kept; upstream v2.5.1 still lacks the guard.
