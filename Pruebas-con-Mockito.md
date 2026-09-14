# Pruebas con Mockito

[`RegistryWithMockTest.java`](../../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java)
prueba `Registry` **sin ninguna base de datos real**: `RegistryRepositoryPort`
se reemplaza por un mock de Mockito. Esto la hace una prueba **unitaria**, no
de integración — nada se está integrando, solo se verifica que `Registry` llama
correctamente a su dependencia. 
La técnica de Mock, en síntesis, se trata de "falsear" componentes y porbar nuestro dominio con ayuda de esas clases "falsas". No solo sirve para validar con respuestas falsas, sino que también permite validar si  mi clase está llamando correctamente a los colaboradores necesarios.


## 12 pruebas, todas en verde

Patrones usados:

```java
// Verificar que SÍ se llamó a save()
verify(repo).save(anyInt(), anyString(), anyInt(), anyBoolean());

// Verificar que NUNCA se llamó a save() (por ejemplo, si el id ya existe)
verify(repo, never()).save(anyInt(), anyString(), anyInt(), anyBoolean());

// Verificar que no hubo ninguna interacción con el repositorio
verifyNoInteractions(repo);
```

### Caso de excepción controlada — fallo en consulta

```java
when(repo.existsById(anyInt())).thenThrow(new SQLException("fallo de conexión"));

assertThrows(RegistryPersistenceException.class,
        () -> registry.registerVoter(persona));
```

### Caso de excepción controlada — fallo al guardar

`save()` es `void`, así que no se puede usar `when(...).thenThrow(...)`. Se usa
`doThrow(...)` en su lugar:

```java
doThrow(new SQLException("fallo al guardar"))
        .when(repo).save(anyInt(), anyString(), anyInt(), anyBoolean());

assertThrows(RegistryPersistenceException.class,
        () -> registry.registerVoter(persona));
```

En ambos casos se confirma que `Registry` **traduce** la excepción técnica
(`SQLException`, de infraestructura) a una excepción de dominio
(`RegistryPersistenceException`) — el llamador nunca ve un detalle de JDBC.

### Otros casos cubiertos

- Casos límite de edad: 0, `MAX_AGE`, `MAX_AGE + 1`.
- Registro exitoso vía mock (`existsById` → `false`, se confirma `save()` invocado).
- Duplicado vía mock (`existsById` → `true`, se confirma `save()` **nunca** invocado).

## Código relevante

- [`Registry.java`](../../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/application/usecase/Registry.java)
- [`RegistryPersistenceException.java`](../../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/application/usecase/RegistryPersistenceException.java)