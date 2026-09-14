(IA basada en mi proyecto)
# Pruebas de Sistema — HTTP (caja negra)

[`RegistryControllerIT.java`](../../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java)
levanta la aplicación **completa** (`@SpringBootTest(webEnvironment = RANDOM_PORT)`)
y la ejercita por HTTP con `TestRestTemplate`, exactamente como lo haría un
cliente real. No conoce ni le importa la implementación interna — solo el
contrato público: `POST /register`.

## Por qué es distinta de las pruebas de integración con H2

`RegistryIT` prueba `Registry` + `RegistryRepository` directamente en Java.
Esta prueba agrega una capa más: el controlador HTTP, la (de)serialización
JSON, y el manejo de excepciones vía `RegistryExceptionHandler`. Un error de
mapeo JSON o un código de estado equivocado **no lo detecta** ninguna prueba de
las capas anteriores — solo una prueba de sistema real.

## 8 pruebas, todas en verde

| Test | Entrada | Resultado esperado |
|---|---|---|
| `shouldRegisterValidPerson` | persona válida | `200 OK`, body `VALID` |
| `shouldReturnDuplicatedWhenIdAlreadyRegistered` | id repetido | `200 OK`, body `DUPLICATED` |
| `shouldReturnUnderageWhenPersonIsMinor` | edad=17 | `200 OK`, body `UNDERAGE` |
| `shouldReturnDeadWhenPersonIsNotAlive` | alive=false | `200 OK`, body `DEAD` |
| `shouldReturnInvalidAgeWhenAgeIsImpossible` | edad=121 | `200 OK`, body `INVALID_AGE` |
| `shouldReturnInvalidWhenIdIsNotPositive` | id=0 | `200 OK`, body `INVALID` |
| `shouldReturnBadRequestWhenGenderIsNotValid` | gender="X" | `400 Bad Request`, body `INVALID_INPUT` |
| `shouldReturnBadRequestWhenJsonIsMalformed` | JSON roto | `400 Bad Request`, body `MALFORMED_JSON` |

Todas usan `assertEquals(...)` real de JUnit — nunca la palabra clave `assert`
de Java, que solo se activa con la bandera `-ea` y haría que la prueba pasara
siempre, incluso ante una respuesta incorrecta.

## Manejo de errores HTTP

Sin `RegistryExceptionHandler`, un género inválido como `"X"` producía un
`500 Internal Server Error` (`IllegalArgumentException` sin capturar) — un
código que dice "falló el servidor" cuando en realidad el cliente envió un
dato malo. Ver el detalle en [`defectos.md`](../../blob/main/defectos.md)
(Defecto 03).

## Evidencia de ejecución

[INSERTAR CAPTURA AQUÍ — consola de `mvn clean verify` mostrando
`Tests run: 8, Failures: 0, Errors: 0` en `RegistryControllerIT`]

[INSERTAR CAPTURA AQUÍ — request/response de Postman o `curl` contra
`POST /register` con una persona válida, mostrando `200 OK` y body `VALID`]

[INSERTAR CAPTURA AQUÍ — request/response con `gender="X"`, mostrando
`400 Bad Request` y body `INVALID_INPUT`]

## Código relevante

- [`RegistryController.java`](../../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryController.java)
- [`RegistryExceptionHandler.java`](../../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryExceptionHandler.java)