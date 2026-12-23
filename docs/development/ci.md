# Integración continua (CI)

El pipeline está en [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml) y se ejecuta en cada pull request y en cada push a `main`.

## Qué hace el job `build`

1. Instala el SDK de .NET indicado en `global.json` (la misma versión que en local).
2. Restaura dependencias, con caché de NuGet. La restauración ejecuta la **auditoría de vulnerabilidades**: un paquete vulnerable genera una advertencia y, como las advertencias son errores, rompe el build.
3. Compila en Release. Cualquier advertencia de compilador o analizador rompe el build.
4. Ejecuta todas las pruebas con Microsoft.Testing.Platform.

El token del workflow tiene solo permiso de lectura (`contents: read`) y una ejecución nueva cancela la anterior de la misma rama.

## Check obligatorio en `main`

El job se llama `build` para poder exigirlo. En GitHub: Settings → Rules → el ruleset de `main` → *Require status checks to pass* → añadir **`build`**. El check solo aparece en la lista después de que el workflow se haya ejecutado al menos una vez.

## Excepción temporal: código de salida 8

`UnitTests` y `ArchitectureTests` todavía no tienen pruebas, y el ejecutor termina con código 8 ("ninguna prueba ejecutada"). El workflow usa `--ignore-exit-code 8` para ignorar **solo** ese caso; una prueba que falla (código 2) sigue rompiendo el CI. Se quitará en F2, cuando exista el primer test de dominio.

## Dependabot

[`.github/dependabot.yml`](../../.github/dependabot.yml) abre PR semanales de actualización para paquetes NuGet, GitHub Actions y la imagen de PostgreSQL en `docker-compose.yml`. Cada actualización se revisa y se fusiona como cualquier otro PR.

## Qué no cubre todavía

- Análisis estático de seguridad (CodeQL) y escaneo avanzado de dependencias: fase F8.
- Pruebas de integración contra PostgreSQL real (Testcontainers): llegan con EF Core en F2. Los runners de Ubuntu de GitHub incluyen Docker.
- Construcción de la imagen Docker y despliegue: fase F9.
