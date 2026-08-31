# custom-api-gateway

[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://www.java.com)

> API Gateway y ruteador inverso dinámico de capa 7 para microservicios con balanceo de carga integrado.

## Tabla de contenidos

- [Background](#background)
- [Features (planeadas)](#features-planeadas)
- [Stack tecnológico](#stack-tecnológico)
- [Quick Start](#quick-start)
- [Arquitectura](#arquitectura)
- [Contribuir](#contribuir)
- [Roadmap](#roadmap)
- [Licencia](#licencia)

## Background

Frente a múltiples microservicios se necesita un punto único de ruteo, rate limiting y tolerancia a fallas. Construirlo sobre Spring Cloud Gateway es días; desde cero es un proyecto de parsing HTTP completo.

## Features (planeadas)

- Núcleo funcional del patrón arquitectónico descrito arriba.
- API clara y desacoplada del framework.
- Cobertura de tests (TDD) del comportamiento central.

## Stack tecnológico

| Capa | Tecnología |
|------|-----------|
| Lenguaje | Java |
| Gateway | Spring Cloud Gateway |
| Estado | Redis (rate limit counters) |
| Resiliencia | Resilience4j (Circuit Breaker) |

## Quick Start

```
# TODO: por definir tras el primer scaffold de build (Maven/Gradle)
```

## Arquitectura

Filtros de pre y post ruteo, políticas adaptativas de limitación de tasa (Token Bucket Rate Limiting) y manejo de tolerancia a fallas mediante Circuit Breaker. MVP recomendado sobre Spring Cloud Gateway; from-scratch implica parsear HTTP/1.1 y connection management.

## Contribuir

Conventional commits con scope `custom-api-gateway`. Ver [CONTRIBUTING.md](CONTRIBUTING.md).
Reglas clave: TDD antes de declarar hecho, JSDoc en símbolos públicos.

## Roadmap

- [ ] Definir build tooling (Maven/Gradle)
- [ ] Implementar MVP del núcleo
- [ ] Tests (TDD)
- [ ] Publicar en GitHub (repo `nedder3/custom-api-gateway`)

## Licencia

[MIT](LICENSE) © nedder3 (Ariel Jaime)
