# 0003. Hash routing with no router dependency

- **Status:** accepted

## Context

The site is served from GitHub Pages under `/SLC/`, which cannot rewrite deep links.

## Decision

Routes are hash-based (`#/rewards`, `#/blocks`, ...) implemented in `routing/useHashRoute.ts` and `routing/routes.tsx` rather than with a router library.

## Consequences

- Deep links work on Pages without a 404 workaround.
- Fewer dependencies; no nested-route features.
