# Pruebas de Integración (H2 y Testcontainers)

## H2 — integración rápida

[`RegistryIT.java`](../../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryIT.java)
conecta el caso de uso `Registry` con la implementación **real** de
`RegistryRepository`, pero contra una base **H2 en memoria**. No hay mocks: si
`Registry` dice `VALID`, se verifica también que el dato quedó persistido de
verdad (`repo.existsById(...)`), aunque en una db "que no es real".

**8 pruebas, todas en verde:**

| Test | Caso |
|---|---|
| `shouldRegisterValidPerson` | Registro válido |
| `shouldPersistValidVoterAndRejectDuplicates` | Duplicado |
| `shouldReturnUnderageWhenPersonIsMinor` | Menor de edad |
| `shouldReturnInvalidAgeWhenAgeIsImpossible` | Edad imposible |
| `shouldReturnDeadWhenPersonIsNotAlive` | Fallecido |
| `shouldReturnInvalidWhenIdIsNotPositive` | Id inválido |
| `shouldFindPersistedRecordById` | Consulta por id existente |
| `shouldReturnEmptyWhenRecordDoesNotExist` | Consulta por id inexistente |

Cada prueba usa su propia base H2 (`regdb_usecase_it`) y limpia el estado en
`@Before`, para no interferir con otras clases de prueba que reutilizan la
misma JVM (Surefire/Failsafe reciclan JVM entre clases).

## Testcontainers — integración con PostgreSQL real

[`RegistryRepositoryPostgresIT.java`](../../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRepositoryPostgresIT.java)
repite los casos clave contra un contenedor **PostgreSQL real**, levantado por
Testcontainers, para detectar divergencias que H2 no puede mostrar por ser
solo una simulación en memoria del motor real.

**5 pruebas implementadas:** válido, duplicado, ida-vuelta de datos, nombre
demasiado largo, y una divergencia real de SQL.

### Divergencia H2 vs. PostgreSQL documentada

`shouldResolveQuotedLowercaseIdentifier`: una columna referenciada entre
comillas dobles, como `"name"`, se resuelve distinto según el motor:

- **H2** pliega identificadores no citados a **MAYÚSCULAS** por defecto → `"name"` (minúsculas, citado) **no encuentra** la columna.
- **PostgreSQL** pliega a **minúsculas** por defecto → `"name"` sí coincide.

El mismo SQL, dos comportamientos distintos. Es exactamente el tipo de defecto
que una suite basada solo en H2 nunca vería.

### Estado actual: `Skipped`

En el entorno de desarrollo actual, Testcontainers **no logra detectar el
daemon de Docker** desde el proceso de Maven, aunque Docker Desktop está
corriendo y responde bien desde la terminal. La condición `@EnabledIf` evalúa
`false` y las 5 pruebas se saltan limpiamente en vez de fallar.

- El código está implementado y revisado — no se modificó para forzar que
  "pasen" artificialmente.
- Documentado como defecto abierto en [`defectos.md`](../../blob/main/defectos.md) (Defecto 01).

## Pruebas con Mockito (resumen — detalle en su propia página)

Complementan lo anterior aislando al caso de uso de cualquier base de datos.
Ver [Pruebas con Mockito](../../wiki/Pruebas-con-Mockito).