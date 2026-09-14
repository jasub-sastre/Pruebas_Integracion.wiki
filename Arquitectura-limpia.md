# Arquitectura limpia del proyecto

El proyecto sigue una separación por capas inspirada en arquitectura limpia: el dominio no depende de frameworks ni de infraestructura, y las
dependencias siempre apuntan **hacia adentro**, es decir, la idea es que funcione lógicamente aún sin haber montado la infraestructura que se montaría en un caso real.


Resumen sugerido por IA:

## Capas

- **`domain/model`** — `Person`, `Gender`, `RegisterResult`. Reglas de negocio
  puras, sin ninguna dependencia externa (ni Spring, ni JDBC).
- **`application/usecase`** — `Registry`, el caso de uso: decide `VALID`,
  `DUPLICATED`, `UNDERAGE`, etc. Depende solo de la interfaz `RegistryRepositoryPort`,
  nunca de la implementación concreta.
- **`application/port/out`** — `RegistryRepositoryPort`: el "puerto" que el caso
  de uso necesita para persistir, sin saber si detrás hay H2, PostgreSQL o un mock.
- **`infrastructure/persistence`** — `RegistryRepository` (implementación JDBC
  real), `RegistryRecord`. Es la única capa que sabe de SQL.
- **`delivery/rest`** — `RegistryController`, `RegistryExceptionHandler`. Traduce
  HTTP ↔ dominio; el caso de uso no sabe que existe HTTP.
- **`config`** — `RegistryConfig`: cablea qué implementación concreta se inyecta
  detrás de cada puerto.

## Por qué esto facilita las pruebas

Como `Registry` solo depende de la interfaz `RegistryRepositoryPort`, se puede
probar de tres formas distintas **sin tocar el caso de uso**:

1. Inyectándole un **mock** de la interfaz (`RegistryWithMockTest`) → prueba unitaria.
2. Inyectándole la implementación real contra **H2** (`RegistryIT`) → integración rápida.
3. Inyectándole la implementación real contra **PostgreSQL** (`RegistryRepositoryPostgresIT`)
   → integración con el motor de producción.

Esa es la ventaja concreta de la arquitectura limpia: la misma lógica de negocio
se valida contra tres "mundos" distintos sin duplicar código de producción.

## Código relevante

- [`Registry.java`](../../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/application/usecase/Registry.java)
- [`RegistryRepositoryPort.java`](../../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/application/port/out/RegistryRepositoryPort.java)
- [`RegistryRepository.java`](../../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRepository.java)
- [`RegistryController.java`](../../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryController.java)