# Stackline changes

## 1.0.3

- Development and build dependencies moved to fixed releases reported by `npm audit`.
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 2).

## 1.0.0

- Scoped maintenance fork of grunt-benchmark@1.0.0; preserve original library/task sources, API, dependencies and engines.
- Replace obsolete lint/release tools with modern development runners, retain functional upstream tests and add packed-consumer integration.
- Gate exact artifacts with full audit, CI, CodeQL, npm provenance and immutable GitHub releases.
