# Contributing

Reglas para contribuir a este proyecto (aplica a Cy y a humanos).

## Commits

Formato [Conventional Commits](https://www.conventionalcommits.org/) con **scope** del proyecto:

```
feat(custom-api-gateway): agregar bus de eventos asíncrono
fix(custom-api-gateway): corregir race condition en el pool de hilos
docs(custom-api-gateway): actualizar README
test(custom-api-gateway): cubrir edge case de encolado
chore: actualizar dependencias
```

Tipos: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `chore`.
`BREAKING CHANGE:` en el body para cambios mayores.

## TDD

Tests antes de declarar hecho. Verificar con `hermes verify`.

## Documentación de código

Todo símbolo público lleva Javadoc. Ver [`docs/CODE-DOCUMENTATION.md`](docs/CODE-DOCUMENTATION.md).

## Diagramas

Cy genera los diagramas en `diagramas/` (mermaid). No son artefactos sueltos: viven en el vault.
