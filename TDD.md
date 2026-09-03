# TDD

## Historia TDD: rojo, verde y mejora

El trabajo se hizo en ciclos cortos: primero se escribió una prueba que mostraba lo que faltaba, luego se agregó el cambio mínimo para que pasara y al final se ordenó el código sin romper las demás pruebas.

| Regla agregada | Rojo | Verde | Mejora |
|---|---|---|---|
| Documento `0` | La prueba esperaba `INVALID`, pero salía `VALID`. | Se validó que el documento fuera mayor que cero. | La condición también cubre documentos negativos. |
| Edad negativa | La prueba esperaba `INVALID_AGE`, pero salía `VALID`. | Se rechazaron las edades menores que cero. | Se dejó clara la edad mínima posible mediante una constante. |
| Menor de edad | Una persona de 17 años todavía salía como válida. | Se devolvió `UNDERAGE` cuando la edad es menor que 18. | Se extrajo la constante de edad mínima para votar. |
| Edad mayor a 120 | Una persona de 121 años todavía salía como válida. | Se rechazaron las edades mayores que 120. | El rango de edad quedó en una sola validación. |
| Documento repetido | El segundo registro devolvía `VALID`. | Se guardaron los documentos ya registrados. | `registeredIds.add(id)` revisa y guarda en una sola operación. |

Al final se ejecutó `mvn clean verify`: 19 pruebas pasaron correctamente.