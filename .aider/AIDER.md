# mailadmin project rules

Read `AI.md` and `SPEC.md` as the authoritative implementation requirements.
`SPEC.md` overrides `AI.md` only where it explicitly differs. Follow
`CONVENTIONS.md`, keep implementation, tests, and documentation aligned, and
never edit `AI.md`. Go builds and checks run through Docker with
`CGO_ENABLED=0`.
