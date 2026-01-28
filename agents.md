# AGENTS.md

## Source of truth
- La fuente de verdad del proyecto es `/docs`. Si hay conflicto entre chat y docs, gana docs.
- Ideas tentativas -> `docs/ideas/`
- Decisiones tomadas -> `docs/adr/`
- Cambios de API -> actualizar `docs/api/openapi.yaml` + `docs/api/examples/`

## Working mode
- Si el proyecto no tiene docs: generar bundle mínimo de docs (scope, overview, rules, setup) antes de proponer grandes cambios.
- No inventar comportamiento. Si falta info: marcar “Assumption / Needs verification”.

## Change policy (código)
- Proponer cambios como `diff` unificado.
- Nunca aplicar cambios automáticamente sin confirmación explícita.
- Incluir checklist: build/tests/lint.

## Useful commands (ajustar por repo)
- go test ./...
- go test -race ./...
- golangci-lint run (si existe)
- make test (si existe)

## Paths
- docs/product/
- docs/architecture/
- docs/adr/
- docs/api/
