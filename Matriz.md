## Matriz de Pruebas de Integración y Sistema
Aquí está la tabla con un una estructura similar a la sugerida y con los casos implementados en el taller
| # | Caso | Entrada | Resultado esperado | Tipo | Test que lo valida |
|---|------|---------|---------------------|------|---------------------|
| 1 | Registro válido | Person(id=100, age=30, alive=true) | `VALID` | H2 | `RegistryIT.shouldRegisterValidPerson` |
| 2 | Registro duplicado | mismo id ya registrado | `DUPLICATED` | H2 | `RegistryIT.shouldPersistValidVoterAndRejectDuplicates` |
| 3 | Menor de edad | age=17 | `UNDERAGE` | H2 | `RegistryIT.shouldReturnUnderageWhenPersonIsMinor` |
| 4 | Edad imposible | age=-1 | `INVALID_AGE` | H2 | `RegistryIT.shouldReturnInvalidAgeWhenAgeIsImpossible` |
| 5 | Persona fallecida | alive=false | `DEAD` | H2 | `RegistryIT.shouldReturnDeadWhenPersonIsNotAlive` |
| 6 | Id inválido | id=0 | `INVALID` | H2 | `RegistryIT.shouldReturnInvalidWhenIdIsNotPositive` |
| 7 | Consulta por id existente | `findById(300)` tras registrar | Optional presente, datos correctos | H2 | `RegistryIT.shouldFindPersistedRecordById` |
| 8 | Consulta por id inexistente | `findById(999)` | Optional vacío | H2 | `RegistryIT.shouldReturnEmptyWhenRecordDoesNotExist` |
| 9 | Guarda cuando no existe | mock: `existsById`→false | `save()` invocado 1 vez | Mock | `RegistryWithMockTest` (caso no-duplicado) |
| 10 | No guarda si ya existe | mock: `existsById`→true | `save()` nunca invocado | Mock | `RegistryWithMockTest` (caso duplicado) |
| 11 | Fallo técnico en consulta | mock: `existsById` lanza `SQLException` | `RegistryPersistenceException` | Mock | `RegistryWithMockTest` (fallo en existsById) |
| 12 | Fallo técnico al guardar | mock: `doThrow` en `save()` | `RegistryPersistenceException` | Mock | `RegistryWithMockTest` (fallo en save) |
| 13 | Registro válido (HTTP) | `POST /register` JSON válido | 200, body `VALID` | HTTP | `RegistryControllerIT.shouldRegisterValidPerson` |
| 14 | Registro duplicado (HTTP) | mismo id | 200, body `DUPLICATED` | HTTP | `RegistryControllerIT.shouldReturnDuplicatedWhenIdAlreadyRegistered` |
| 15 | Menor de edad (HTTP) | age=17 | 200, body `UNDERAGE` | HTTP | `RegistryControllerIT.shouldReturnUnderageWhenPersonIsMinor` |
| 16 | Fallecido (HTTP) | alive=false | 200, body `DEAD` | HTTP | `RegistryControllerIT.shouldReturnDeadWhenPersonIsNotAlive` |
| 17 | Edad imposible (HTTP) | age=121 | 200, body `INVALID_AGE` | HTTP | `RegistryControllerIT.shouldReturnInvalidAgeWhenAgeIsImpossible` |
| 18 | Id inválido (HTTP) | id=0 | 200, body `INVALID` | HTTP | `RegistryControllerIT.shouldReturnInvalidWhenIdIsNotPositive` |
| 19 | Género inválido | gender="X" | 400, body `INVALID_INPUT` | HTTP | `RegistryControllerIT.shouldReturnBadRequestWhenGenderIsNotValid` |
| 20 | JSON malformado | JSON con sintaxis rota | 400, body `MALFORMED_JSON` | HTTP | `RegistryControllerIT.shouldReturnBadRequestWhenJsonIsMalformed` |
| 21 | Registro válido (Postgres real) | Person id=200, age=30, alive=true | `VALID` | Testcontainers | `RegistryRepositoryPostgresIT` (caso válido) — *Skipped, ver defectos.md* |
| 22 | Registro duplicado (Postgres real) | mismo id | `DUPLICATED` | Testcontainers | `RegistryRepositoryPostgresIT` (caso duplicado) — *Skipped* |
| 23 | Ida y vuelta de datos | `save()` + `findById()` | datos idénticos a los guardados | Testcontainers | `RegistryRepositoryPostgresIT` (ida-vuelta) — *Skipped* |
| 24 | Nombre demasiado largo | name > límite de columna | comportamiento validado por la BD | Testcontainers | `RegistryRepositoryPostgresIT` (nombre largo) — *Skipped* |
| 25 | Divergencia H2 vs. PostgreSQL | columna entre comillas `"name"` | falla en H2 (pliega a mayúsculas), funciona en Postgres (pliega a minúsculas) | Testcontainers | `RegistryRepositoryPostgresIT.shouldResolveQuotedLowercaseIdentifier` — *Skipped* |
| 26 | Contrato: votante válido | `POST /register` válido (Pact) | 200, body `VALID` | Pact (consumidor + proveedor) | `CertificadoServicePactTest.votanteValido` / `RegistraduriaProviderPactIT` |
| 27 | Contrato: votante duplicado | `POST /register` duplicado (Pact) | 200, body `DUPLICATED` | Pact | `CertificadoServicePactTest.votanteDuplicado` / `RegistraduriaProviderPactIT` |
| 28 | Contrato: votante menor de edad | `POST /register` menor (Pact) | 200, body `UNDERAGE` | Pact | `CertificadoServicePactTest.votanteMenorDeEdad` / `RegistraduriaProviderPactIT` |
| 29 | Ruptura de contrato detectada | proveedor cambia respuesta a minúsculas | verificación Pact falla (`body mismatch` en las 3 interacciones) | Pact | `RegistraduriaProviderPactIT` (ejecución manual documentada, revertida) — evidencia en `defectos.md` |