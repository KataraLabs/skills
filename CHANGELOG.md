# Changelog

Each release is a tag and a reproducible archive built with `node scripts/release.mjs VERSION`.

## 0.1.6

- Adds RSA Watch (`catalog:rsa-watch`): a passive, read-only inventory of a project's RSA
  dependencies, written up as a local readiness report. It is an optional workflow skill, off by
  default, copied from chrisfusillo/rsa-watch under the MIT license and edited in two lines so it
  names no particular product or tool.

## 0.1.5

- Removes three skills built around a vendor's hosted products: cloud accessibility scans, CI
  templates wired to a hosted grid, and agent testing through the vendor's tool.

## 0.1.4

- Treats test-framework migration, flaky-test fixes and API tooling skills (GraphQL and gRPC,
  OpenAPI, mocking, test generation) as framework skills with project signals.
- Refuses generic manifests such as `package.json` as framework signals.

## 0.1.3

- Every index entry carries `sha256` (null when the skill is not servable) and `default`.

## 0.1.2

- Quotes front matter descriptions that a strict YAML parser rejects, and tests every SKILL.md
  with one.

## 0.1.1

- Classifies every skill by `kind`, `default` and `servable`, with project signals for language
  and framework skills.
