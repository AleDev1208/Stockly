# Stockly

[![CI](https://github.com/AleDev1208/Stockly/actions/workflows/ci.yml/badge.svg)](https://github.com/AleDev1208/Stockly/actions/workflows/ci.yml)

## In short

Stockly is a multi-tenant inventory management REST API (B2B SaaS) built with **C# 14, .NET 10, ASP.NET Core, EF Core and PostgreSQL**. The focus is on data integrity (atomic stock updates, immutable movements), tenant isolation and a maintainable modular architecture. The project is documented in Spanish; architecture decisions live in [`docs/architecture/decisions/`](docs/architecture/decisions/). **Status: early stage** — the architecture, CI and local environment are in place; business features start in phase F2. To run it locally: `docker compose up -d`, then `dotnet run --project src/Stockly.Api` (details below).

---

## ¿Qué es Stockly?

API de gestión de inventario para pequeñas y medianas empresas. Permite que varias empresas usen la misma plataforma sin acceder a los datos de las demás, y mantiene existencias consistentes con trazabilidad de cada cambio.

Es un proyecto con doble objetivo: **portafolio profesional** de backend .NET y **base de un producto comercial**. Se desarrolla con asistencia de IA siguiendo buenas prácticas, según la guía de MoureDev.

**Funcionalidades previstas del MVP:** productos, categorías, proveedores y almacenes; entradas, salidas, ajustes, transferencias y reversiones de inventario; historial y reportes; usuarios, roles y aislamiento entre empresas. El alcance completo está en la [hoja de ruta](docs/roadmap.md).

## Estado actual

> **Todavía no hay funcionalidad de negocio.** Hoy existe la base técnica: solución, entorno local, API con salud y manejo de errores, y CI.

| Fase | Contenido | Estado |
|---|---|---|
| F0 | Especificación, ADR y modelo de amenazas | Completa |
| F1 | Fundaciones: solución, Docker Compose, API base, CI, README | En curso (último issue) |
| F2 | Dominio y multi-tenancy base con EF Core | Pendiente |
| F3 – F10 | Primer caso de uso, identidad, catálogo, inventario, seguridad, despliegue | Pendiente |

El plan completo por fases está en la sección 15 de la [hoja de ruta](docs/roadmap.md).

## Stack

| Área | Tecnología |
|---|---|
| Lenguaje y plataforma | C# 14, .NET 10 (LTS), ASP.NET Core con Controllers |
| Datos | PostgreSQL 18, EF Core 10 (a partir de F2) |
| Logging | Serilog (JSON estructurado) |
| Pruebas | xUnit v3 con Microsoft.Testing.Platform, `WebApplicationFactory` |
| Entorno local | Docker Compose |
| CI | GitHub Actions, Dependabot |

## Arquitectura

Monolito modular con Clean Architecture pragmática. Las dependencias apuntan hacia el dominio:

```text
Api ──► Application ──► Domain
 └────► Infrastructure ──► Application, Domain
```

Decisiones que condicionan el diseño (cada una tiene su ADR en [`docs/architecture/decisions/`](docs/architecture/decisions/)):

- **Multi-tenancy lógico** en una sola base de datos, con el tenant tomado siempre de la identidad validada ([ADR-0005](docs/architecture/decisions/0005-multi-tenancy-logico.md)).
- **Saldos sin sobreventa** mediante un `UPDATE` condicional atómico y una restricción en la base de datos ([ADR-0009](docs/architecture/decisions/0009-concurrencia-del-saldo.md)).
- **Movimientos inmutables**; los errores se corrigen con movimientos compensatorios ([ADR-0006](docs/architecture/decisions/0006-movimientos-inmutables.md)).
- **Identidad** con ASP.NET Core Identity y JWT de vida corta ([ADR-0010](docs/architecture/decisions/0010-identidad-y-autenticacion.md)).

El análisis de amenazas está en [`docs/security/threat-model.md`](docs/security/threat-model.md).

## Puesta en marcha

### Requisitos

- [.NET SDK 10](https://dotnet.microsoft.com/download) (versión fijada en `global.json`)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) en marcha

### 1. Base de datos

```bash
cp .env.example .env        # cambia la contraseña por una propia
docker compose up -d
docker compose ps           # debe indicar "healthy"
```

PostgreSQL queda disponible en `localhost:5434`. Más detalles en [`docs/development/local-environment.md`](docs/development/local-environment.md).

### 2. API

```bash
dotnet run --project src/Stockly.Api --launch-profile http
```

Comprueba que responde:

```bash
curl http://localhost:5139/health/live
```

### Compilar y probar

```bash
dotnet build Stockly.slnx -c Release
dotnet test --solution Stockly.slnx -c Release
```

`dotnet test` usa Microsoft.Testing.Platform (configurado en `global.json`); la sintaxis `dotnet test Stockly.slnx` **no** funciona. Más información en [`docs/development/ci.md`](docs/development/ci.md).

## Estructura del repositorio

```text
src/        Stockly.Domain · Application · Infrastructure · Api
tests/      Stockly.UnitTests · IntegrationTests · ArchitectureTests
docs/       roadmap, ADR, modelo de amenazas y guías de desarrollo
.github/    CI, Dependabot y plantillas de issues y pull requests
```

## Documentación

- [Hoja de ruta y especificación](docs/roadmap.md)
- [Decisiones de arquitectura (ADR)](docs/architecture/decisions/README.md)
- [Modelo de amenazas](docs/security/threat-model.md)
- [API base: salud, errores, correlación y logs](docs/development/api-base.md)
- [Dependencias y configuración de compilación](docs/development/dependencies.md)
- [Entorno local](docs/development/local-environment.md)
- [Integración continua](docs/development/ci.md)

## Flujo de trabajo

El repositorio se trata como un producto profesional: cada cambio nace de un **issue**, se desarrolla en una **rama** propia, se integra mediante un **pull request** con el CI en verde y se fusiona con **squash merge**. Los commits siguen [Conventional Commits](https://www.conventionalcommits.org/). `main` está protegida y no admite commits directos.

## Licencia

Copyright © 2026. **Todos los derechos reservados.** El código se publica para que pueda consultarse como muestra de trabajo; no se concede permiso para copiarlo, modificarlo, distribuirlo ni usarlo con fines comerciales sin autorización expresa.
