# Changelog

This file is maintained by hand. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Security

- Clear open Dependabot alerts: bump `@modelcontextprotocol/sdk`, `jsforce`, `zod` and dev tooling, and add npm `overrides` pinning patched transitive versions (`cross-spawn`, `@hono/node-server`, `handlebars`, `js-yaml`, `esbuild`, and the npm copy pulled in by semantic-release). The runtime image now runs `apk upgrade` and drops the unused npm CLI to clear Trivy image findings.
- Bump vite to 8.4.3 (via lockfile refresh) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).

### Added
- Initial release. Streamable-HTTP MCP server backed by `jsforce` 3.x with two auth flows (OAuth Client Credentials + Username/Password) and per-request credential injection from `X-Salesforce-*` headers for the WYRE Gateway BYOC pattern. Six CRM tools shipped: `salesforce_search_objects`, `salesforce_describe_object`, `salesforce_query_records`, `salesforce_aggregate_query`, `salesforce_dml_records`, `salesforce_search_all`. Apex / EXECUTE_ANONYMOUS / custom-object-creation surfaces deliberately not shipped — scope-fit to CRM data, not DX/admin. Health probe at `/health` returns build metadata + auth-mode + transport. Container default: HTTP on `:8080`, single-instance always-warm to match the gateway sidecar pattern.
