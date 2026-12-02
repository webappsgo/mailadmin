# mailadmin project rules

Read `AI.md` and `SPEC.md` as the authoritative implementation requirements.
`SPEC.md` overrides `AI.md` only where it explicitly differs. Read the
applicable `.windsurf/rules/*.md` before editing and keep implementation,
tests, and documentation aligned. Go builds and checks run through Docker
with `CGO_ENABLED=0`; do not edit `AI.md`.
