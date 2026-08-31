# TDD — Red, Green, Refactor

El desarrollo de `Registry` se realizó de forma incremental aplicando el ciclo TDD: primero se crea una prueba que evidencia un comportamiento faltante, después se implementa el cambio mínimo para hacerla pasar y finalmente se mejora el código sin romper las pruebas existentes.

## Iteración 1 — Documento igual a cero

**Rojo:** se creó `shouldRejectWhenIdIsZero`. Inicialmente la prueba esperaba `INVALID`, pero el servicio devolvía `VALID`.

**Verde:** se agregó la validación de documento inválido en `Registry`.

**Refactor:** la condición se generalizó como `id <= 0`, lo que también cubre documentos negativos.

## Iteración 2 — Edad negativa

**Rojo:** se creó `shouldRejectWhenAgeIsNegative`. La prueba esperaba `INVALID_AGE`, pero inicialmente se obtenía `VALID`.

**Verde:** se agregó la validación para rechazar edades menores que cero.

**Refactor:** la validación de edad se expresó con constantes para hacer explícitos los límites del dominio.

## Iteración 3 — Persona menor de edad

**Rojo:** se creó `shouldRejectUnderageAt17` para una persona viva, con documento válido y edad de 17 años.

**Verde:** se agregó la regla que devuelve `UNDERAGE` cuando la edad es menor a 18 años.

**Refactor:** se extrajo la constante `MINIMUM_VOTING_AGE` para evitar números mágicos.

## Iteración 4 — Edad superior al límite

**Rojo:** se creó `shouldRejectWhenAgeIsOver120`. La prueba esperaba `INVALID_AGE`, mientras que el comportamiento inicial era `VALID`.

**Verde:** se agregó la validación para rechazar edades mayores a 120 años.

**Refactor:** las validaciones inferior y superior se conservaron en una única regla de rango usando `MINIMUM_POSSIBLE_AGE` y `MAXIMUM_AGE`.

## Iteración 5 — Documento duplicado

**Rojo:** se creó `shouldRejectWhenIsDuplicated`, registrando dos personas válidas con el mismo documento.

**Verde:** se incorporó un conjunto de documentos registrados para que el primer registro devuelva `VALID` y el segundo `DUPLICATED`.

**Refactor:** se usó `registeredIds.add(id)` como una sola operación para registrar y verificar duplicados.

## Evidencia

Al finalizar las iteraciones se ejecutó `mvn clean verify` con 18 pruebas exitosas.

- [[Implementación de Registry](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java)](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java)
- [[Pruebas unitarias de Registry](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java)](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java)