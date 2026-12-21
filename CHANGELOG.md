# Changelog

## Unreleased (1.x)

Nothing is released yet. Profile schema 1.

- Updated: The Plone profile probes a real Plone 6 site (front page, login form, the anonymous redirect
  to the login, missing page) instead of a fixture's paths.
- Added: Profile for Any HTTP application (proxy only, no companion): version matrix, transport, conformance probes.
- Added: Schema validation in CI and a weekly check of the current upstream releases against the version matrix.
- Added: Install and upgrade notes in the README; static analysis and coding standard for the
  scripts in CI.
