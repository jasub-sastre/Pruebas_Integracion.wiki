# Resultados de cobertura — JaCoCo

## Cómo se generó este reporte

El proyecto genera **dos** archivos de ejecución (`jacoco.exec` de Surefire,
`jacoco-it.exec` de Failsafe) porque hay pruebas `*Test` y `*IT` corriendo en
fases distintas. Se agregó una ejecución `merge` al `jacoco-maven-plugin` para
combinarlos en `jacoco-merged.exec` antes de generar el reporte final —
sin el merge, cada reporte por separado subestima la cobertura real, ya que
cada uno solo ve la mitad de las pruebas.

**El reporte que cuenta es `target/site/jacoco-merged/index.html`.**

## Resumen global

| Métrica | Cobertura |
|---|---|
| **Instrucciones** | **94%** (31 de 570 sin cubrir) |
| **Ramas** | 87% (3 de 24 sin cubrir) |
| **Líneas** | 160 de 163 (98%) |
| **Métodos** | 50 de 52 (96%) |
| **Clases** | 13 de 13 (100%) |

✅ Cumple el mínimo de **≥80% global**.

## Cobertura por paquete

| Paquete | Cobertura de instrucciones |
|---|---|
| `application.usecase` | **100%** |
| `config` | 100% |
| `certificados` | 100% |
| `domain.model` | 96% |
| `infrastructure.persistence` | 97% |
| `delivery.rest` | **88%** |
| `domain.model.rq` | 67% |

✅ Cumple el mínimo de **≥70% en `application` y `delivery`** (100% y 88%
respectivamente).

## Qué quedó sin cubrir, y por qué

- **`domain.model.rq` (67%)** — el constructor de conveniencia
  `PersonDTO(String, int, int, String, boolean)` no se usa en el flujo real:
  Jackson deserializa el JSON de entrada con el constructor vacío + setters,
  no con este constructor de todos los argumentos. Se decidió **no** escribirle
  un test artificial solo para subir el número — es un gap aceptado.
- **`infrastructure.persistence` (97%, 62% de ramas)** — quedan algunas ramas
  del manejo de excepción de `save()` sin cubrir (`catch (SQLException e) { con.rollback(); ... }`),
  porque forzar un fallo exactamente en el punto del `commit()` requeriría un
  mock de `Connection` en vez de H2 real. Se dejó como gap aceptado en favor de
  mantener la prueba simple y real.
- **`RegistryApplication`** (clase `main()` de Spring Boot) se **excluyó**
  explícitamente de JaCoCo — es boilerplate de arranque sin lógica de negocio;
  forzar un test sobre `main()` no aporta valor real de calidad.

## Evidencia
94% global:
<img width="1365" height="333" alt="image" src="https://github.com/user-attachments/assets/8374b585-12fd-4440-9e70-82186489ee41" />
application.uscase al 100%:

<img width="1001" height="200" alt="image" src="https://github.com/user-attachments/assets/01350662-07dc-46e6-b4aa-663bb55639ed" />