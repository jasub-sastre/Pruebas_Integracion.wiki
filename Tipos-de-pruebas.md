# Tipos de pruebas: unitaria, integración y sistema

## Comparación

| | Unitaria | Integración | Sistema |
|---|---|---|---|
| **Qué verifica** | Una clase o método aislado | Que dos o más componentes reales trabajen juntos correctamente | El comportamiento del software completo, como caja negra |
| **Colaboradores** | Simulados (mocks/stubs) | Al menos uno es real (BD, otro servicio) | Todos reales; se entra por la interfaz pública |
| **Velocidad** | Muy rápida | Media (toca infraestructura) | Más lenta (levanta la app completa) |
| **Convención de nombre en este proyecto** | `*Test.java` | `*IT.java` | `*IT.java` |
| **Quién la ejecuta** | Surefire (`mvn test`) | Failsafe (`mvn verify`) | Failsafe (`mvn verify`) |
| **Ejemplo en el proyecto** | `RegistryWithMockTest` | `RegistryIT` (H2), `RegistryRepositoryPostgresIT` (Testcontainers) | `RegistryControllerIT` (HTTP) |

## Por qué importa la convención de nombres

`*Test.java` lo ejecuta Surefire en `mvn test` — rápido, sin tocar infraestructura
real. `*IT.java` lo ejecuta Failsafe en `mvn verify` — sí toca base de datos u
HTTP real. **Nunca se nombra `*Test` a una prueba que usa H2, PostgreSQL o HTTP
real**, porque la volvería parte del ciclo rápido de desarrollo, haciéndolo lento
y frágil sin que nadie lo note hasta que ya es tarde.

## Dónde vive cada técnica en este proyecto

- **Unitaria + mocks** → [`RegistryWithMockTest.java`](../../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java)
- **Integración con H2** → [`RegistryIT.java`](../../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryIT.java)
- **Integración con PostgreSQL real** → [`RegistryRepositoryPostgresIT.java`](../../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRepositoryPostgresIT.java)
- **Contract testing (consumidor/proveedor)** → [`CertificadoServicePactTest.java`](../../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/certificados/CertificadoServicePactTest.java) / [`RegistraduriaProviderPactIT.java`](../../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistraduriaProviderPactIT.java)
- **Sistema (HTTP, caja negra)** → [`RegistryControllerIT.java`](../../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java)

> Ajustá las rutas de los enlaces `blob/main/...` a la ubicación real de tu repo.