# Changelog

## 2.0.19 (2026-12-16)

### Security

- Upgrade `google.golang.org/grpc` to v1.85.1 (memory kept by rejected RPCs).
- Upgrade the OpenTelemetry modules to v1.48.0, `jaegerremote` to v0.39.0 (memory exhaustion from oversized sampling responses) and `otelhttptrace` to v0.73.0 (sensitive response headers in spans).

## 2.0.18 (2026-12-09)

### Security

- Build with Go 1.26.12 to fix CVE-2026-97053 (HTTPS proxy HTTP/2 connection
  pooling), CVE-2026-97047 (quadratic HTTP/2 trailer CPU) and CVE-2026-97044
  (IDNA Punycode CPU) in `net/http`.
- Upgrade `golang.org/x/net` to v0.64.0 for the matching `idna` and `http2`
  trailer fixes.

## 2.0.17 (2026-11-17)

### Security

- Build with Go 1.26.11 to fix CVE-2026-97054 (GO-2026-6859), an HTTP/1 server
  crash from a `net/http` MaxBytesReader header race.

## 2.0.16 (2026-11-10)

### Security

- Upgrade `golang.org/x/net` to v0.62.0 to fix CVE-2026-97045 (GO-2026-6866)
  and CVE-2026-78661 (GO-2026-6860) in the HTML parser.
- Upgrade `github.com/klauspost/compress` to v1.20.2 to fix GO-2026-6865.

### Notes

- The `v2.0.16` archive is unsigned for internal Grafana installations that
  explicitly allow the plugin ID.

## 2.0.15 (2026-10-26)

### Fixed

- Include the SQL NULL scanning fix from 2.0.14, whose release was blocked
  by the security scan before any artifacts were published.

### Security

- Build with Go 1.26.10 to fix GO-2026-6809 in certificate validation.

### Notes

- The `v2.0.15` archive is unsigned for internal Grafana installations that
  explicitly allow the plugin ID.

## 2.0.14 (2026-10-26)

### Fixed

- Preserve SQL NULL values when scanning text, numeric, boolean, and timestamp
  columns instead of failing the query with a SQL scan error.
- Preserve NULL binary values separately from empty binary values while retaining
  hexadecimal encoding and UTF-8 repair for non-null results.

### Notes

- The `v2.0.14` archive is unsigned for internal Grafana installations that
  explicitly allow the plugin ID.

## 2.0.13 (2026-10-12)

### Security

- Build all six backend targets with Go 1.26.9 to include the October 8
  standard library and toolchain security fixes.
- Upgrade `golang.org/x/net` to v0.60.0 to fix the reported HTTP/2
  flow-control, SETTINGS, response-header, trailer, and HPACK vulnerabilities.

### Notes

- The `v2.0.13` archive is unsigned for internal Grafana installations that
  explicitly allow the plugin ID.

## 2.0.12 (2026-10-07)

### Security

- Build with Go 1.26.8 to fix standard library vulnerabilities GO-2026-6090
  (`crypto/tls`) and GO-2026-5972 (`encoding/asn1`).
- Bump `google.golang.org/grpc` to v1.83.2 to fix GO-2026-6443 and
  GO-2026-6348.
- Bump OpenTelemetry modules to v1.47.0 to fix GO-2026-6505.
- Bump `grafana-plugin-sdk-go` to v0.296.5 and refresh other Go dependencies.

### Notes

- The `v2.0.12` archive is unsigned for internal Grafana installations that
  explicitly allow the plugin ID.

## 2.0.11 (2026-07-30)

### Fixed

- Apply the existing SQL syntax palette in the query editor so keywords,
  strings, numbers, functions, operators, and comments are visually distinct.

### Notes

- The `v2.0.11` archive is unsigned for internal Grafana installations that
  explicitly allow the plugin ID.

## 2.0.10 (2026-07-30)

### Fixed

- Encode Vertica `BINARY`, `VARBINARY`, and `LONG VARBINARY` results as
  hexadecimal strings so arbitrary bytes cannot break protobuf serialization.
- Repair malformed UTF-8 in textual query results before returning Grafana data
  frames.

### Notes

- The `v2.0.10` archive is unsigned for internal Grafana installations that
  explicitly allow the plugin ID.

## 2.0.9 (2026-07-30)

### Changed

- Updated the backend toolchain to Go 1.26.5 and refreshed backend dependencies
  for security maintenance.
- Migrated the frontend build away from deprecated `@grafana/toolkit` to the
  current Webpack-based tooling.
- Replaced legacy CI and release paths with current verification and unsigned
  release automation.

### Security

- `govulncheck` reported no vulnerability reachable from code built by
  `./...`. It reported `GO-2026-5970` for indirect `golang.org/x/text@v0.37.0`
  as a package result and `GO-2026-5942` for indirect
  `golang.org/x/net@v0.55.0` as a module result; neither was reached from the
  plugin's built code paths and neither is described as a reachable
  vulnerability.

### Notes

- No datasource behavior change is intended. The `v2.0.9` archive is unsigned
  for internal Grafana installations that explicitly allow the plugin ID.

## 1.0.0 (Unreleased)

Initial release.
