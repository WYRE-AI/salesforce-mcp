# Changelog

This file is maintained by hand. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Fixed

- **Malformed `Host` or request-target input returned HTTP 500 before authentication (WYREAI-741).** The request
  target was parsed against the client-supplied `Host` header, and a value that did not parse
  (or a target such as `//`) threw before authentication. The fix now parses the target against a
  fixed base, makes unparseable targets return a JSON 400 response, and lets routing ignore `Host`.

### Security

- Bump `@hono/node-server` from 1.19.x to 2.1.13 (npm override `^2.1.6`; transitive via `@modelcontextprotocol/sdk`) to clear GHSA-rmxm-3fg6-px4f (`serveStatic` double-decodes the request path) and the 2.1.6 fixes for GHSA-jpvv-r467-5p4w and GHSA-qv5m-9pm6-hqp3. Major bump: 2.x needs Node 20 or later, and the MCP HTTP transport API is unchanged.
- Clear open Dependabot alerts: bump `@modelcontextprotocol/sdk`, `jsforce`, `zod` and dev tooling, and add npm `overrides` pinning patched transitive versions (`cross-spawn`, `@hono/node-server`, `handlebars`, `js-yaml`, `esbuild`, and the npm copy pulled in by semantic-release). The runtime image now runs `apk upgrade` and drops the unused npm CLI to clear Trivy image findings.
- Bump vite to 8.4.3 (via lockfile refresh) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).

### Added
- Initial release. Streamable-HTTP MCP server backed by `jsforce` 3.x with two auth flows (OAuth Client Credentials + Username/Password) and per-request credential injection from `X-Salesforce-*` headers for the WYRE Gateway BYOC pattern. Six CRM tools shipped: `salesforce_search_objects`, `salesforce_describe_object`, `salesforce_query_records`, `salesforce_aggregate_query`, `salesforce_dml_records`, `salesforce_search_all`. Apex / EXECUTE_ANONYMOUS / custom-object-creation surfaces deliberately not shipped — scope-fit to CRM data, not DX/admin. Health probe at `/health` returns build metadata + auth-mode + transport. Container default: HTTP on `:8080`, single-instance always-warm to match the gateway sidecar pattern.

### Changed

- Release images are now signed with cosign keyless signing (Sigstore, GitHub OIDC), by digest. The release workflow pin moves to `WYRE-AI/reusable-workflows@4c8ca03`, and the caller grants `actions: read` where it was missing. See "Verifying the image" in the README.
