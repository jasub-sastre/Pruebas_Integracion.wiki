# Conclusiones técnicas y reflexión final


## Reflexión final



### ¿Qué beneficios observás en usar mocks frente a H2 o base real?

Los mocks son buenos para validar casos especificos y reacciones a ciertas dependencias, pero a la hora de testear si en verdad funcionaría con una conexión real, es más útil hacer las pruebas con H2 y Postgres. Aunque estas últimas ofrecen conexiones con bases de datos "temporales", es importante mencionar que H2 no nos da la posibilidad de testear con el motor real, pero si quieremos hacerlo con el motor de base de datos, lo mejor sería optar por postgres.mporal", pero si quieremos hacerlo con el motor de base de datos, lo mejor sería optar por postgres.


