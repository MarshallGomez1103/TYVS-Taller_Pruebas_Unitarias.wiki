# Clases de Equivalencia y Valores Límite

Las entradas de `registerVoter` se agruparon en clases de equivalencia: conjuntos de valores que deben producir el mismo resultado. También se probaron los valores límite, porque son los puntos donde suele cambiar el comportamiento.

| Clase o límite | Entrada representativa | Resultado esperado | Prueba que lo cubre |
|---|---|---|---|
| Persona nula | `person = null` | `INVALID` | `shouldReturnInvalidWhenPersonIsNull` |
| Documento negativo | Persona viva, `id = -6`, edad 27 | `INVALID` | `shouldRejectWhenIsNegative` |
| Límite de documento inválido | Persona viva, `id = 0`, edad 25 | `INVALID` | `shouldRejectWhenIdIsZero` |
| Documento válido | Persona viva, `id > 0` | Continúa con las demás reglas | `shouldRegisterValidPerson` |
| Persona no viva | Persona no viva, edad 40, id válido | `DEAD` | `shouldRejectDeadPerson` |
| Edad bajo el mínimo biológico | Persona viva, edad `-1` | `INVALID_AGE` | `shouldRejectWhenAgeIsNegative` |
| Límite inferior válido de edad | Persona viva, edad `0` | `UNDERAGE` | `shouldReturnUnderageWhenAgeIsZero` |
| Límite superior de menor de edad | Persona viva, edad `17` | `UNDERAGE` | `shouldRejectUnderageAt17` |
| Límite inferior de mayoría de edad | Persona viva, edad `18` | `VALID` | `shouldAcceptAdultAt18` |
| Límite superior válido de edad | Persona viva, edad `120` | `VALID` | `shouldAcceptMaxAge120` |
| Edad superior al límite biológico | Persona viva, edad `121` | `INVALID_AGE` | `shouldRejectWhenAgeIsOver120` |
| Documento duplicado | Dos personas válidas con el mismo `id` | Primer registro `VALID`; segundo `DUPLICATED` | `shouldRejectWhenIsDuplicated` |

## Justificación de los límites

Los límites de edad comprobados son `-1`, `0`, `17`, `18`, `120` y `121`. Estos valores validan cada transición entre edad imposible, menor de edad, persona habilitada para votar y edad superior al máximo permitido.

Para el documento se probaron valores negativos, cero y valores positivos. El valor `0` separa los documentos inválidos de los válidos.

También se verificó la clase de equivalencia de persona no viva, la entrada nula y la unicidad del documento.

## Orden de evaluación

Las reglas se validan en el orden definido por el dominio. Por ejemplo, una persona no viva se rechaza con `DEAD` antes de evaluar si es menor de edad. Esto permite que el resultado represente la primera regla que no se cumple.

## Código relacionado

- [Pruebas de límites y equivalencias](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java)
- [Reglas de negocio implementadas](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java)