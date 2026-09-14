# Registraduría — Taller de Pruebas de Integración y Sistema
(Profe, de aquí en adelante, la mayoría del texto está hecho por IA...)

## Dominio del sistema

Este proyecto simula el proceso de **registro de votantes de una Registraduría**.
Dado un ciudadano (nombre, id, edad, género, si está vivo), el sistema decide si
puede registrarse como votante válido o por qué no:

| Resultado | Significa |
|---|---|
| `VALID` | Persona viva, mayor de edad, id válido, no registrada antes |
| `DUPLICATED` | El id ya fue registrado |
| `UNDERAGE` | Edad entre 0 y 17 años |
| `INVALID_AGE` | Edad biológicamente imposible (<0 o >120) |
| `DEAD` | La persona no está viva |
| `INVALID` | Id nulo o ≤ 0 |

Además, un segundo servicio — **emisión de certificados electorales**
(`edu.unisabana.tyvs.certificados`) — consume el endpoint `/register` de la
Registraduría para decidir si emite un certificado. Esa relación
consumidor→proveedor es la que se prueba con **contract testing (Pact)**.

## Propósito del taller

Aprender la diferencia entre pruebas **unitarias**, **de integración** y **de
sistema**, aplicando 5 técnicas sobre el mismo dominio: **H2**, **Mockito**,
**Testcontainers** (PostgreSQL real), **Pact** (contract testing) y **pruebas
HTTP de sistema** (caja negra).

## Equipo

| Integrante | Correo institucional |
|---|---|
| Jasub Sastre | davidsaar@unisabana.edu.co |

*(Único integrante del proyecto.)*

## Cómo navegar este Wiki

- [Tipos de pruebas](../../wiki/Tipos-de-pruebas)
- [Arquitectura limpia](../../wiki/Arquitectura-limpia)
- [Pruebas de Integración](../../wiki/Pruebas-de-Integración)
- [Pruebas con Mockito](../../wiki/Pruebas-con-Mockito)
- [Pruebas de Sistema (HTTP)](../../wiki/Pruebas-de-Sistema-HTTP)
- [Resultados JaCoCo](../../wiki/Resultados-JaCoCo)
- [Conclusiones técnicas y reflexión final](../../wiki/Conclusiones-técnicas)

> Ajustá los enlaces de arriba al nombre exacto que le pusiste a cada página en tu Wiki.