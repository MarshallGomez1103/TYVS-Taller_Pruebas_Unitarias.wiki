# Patrón AAA

## Cómo se organizan las pruebas

Cada prueba sigue tres momentos:

- **Arrange:** preparar la persona y el estado necesario.
- **Act:** ejecutar `registerVoter`.
- **Assert:** comprobar el resultado esperado.

Ejemplo: una persona viva de 17 años, con documento válido, debe recibir `UNDERAGE`.

```java
// Arrange
Person person = new Person("Isabel", 4, 17, Gender.FEMALE, true);

// Act
RegisterResult result = registry.registerVoter(person);

// Assert
assertEquals(RegisterResult.UNDERAGE, result);
```

También se crea un `Registry` nuevo antes de cada prueba. Así, un documento registrado en una prueba no afecta otra prueba.

---

# Clases de Equivalencia y Valores Límite

| Caso | Dato usado | Resultado esperado | Prueba |
|---|---|---|---|
| Persona nula | `null` | `INVALID` | `shouldReturnInvalidWhenPersonIsNull` |
| Documento negativo | `id = -6` | `INVALID` | `shouldRejectWhenIsNegative` |
| Documento cero | `id = 0` | `INVALID` | `shouldRejectWhenIdIsZero` |
| Persona no viva | `alive = false` | `DEAD` | `shouldRejectDeadPerson` |
| Edad imposible inferior | `age = -1` | `INVALID_AGE` | `shouldRejectWhenAgeIsNegative` |
| Edad 0 | `age = 0` | `UNDERAGE` | `shouldReturnUnderageWhenAgeIsZero` |
| Última edad menor | `age = 17` | `UNDERAGE` | `shouldRejectUnderageAt17` |
| Primera edad para votar | `age = 18` | `VALID` | `shouldAcceptAdultAt18` |
| Edad máxima válida | `age = 120` | `VALID` | `shouldAcceptMaxAge120` |
| Edad superior al máximo | `age = 121` | `INVALID_AGE` | `shouldRejectWhenAgeIsOver120` |
| Documento repetido | mismo `id` dos veces | segundo: `DUPLICATED` | `shouldRejectWhenIsDuplicated` |
| Documento inválido y persona no viva | `id = 0`, `alive = false` | `INVALID` | `shouldReturnInvalidWhenDeadPersonHasInvalidId` |

Los valores `-1`, `0`, `17`, `18`, `120` y `121` se eligieron porque son los puntos donde cambia el resultado de la regla de edad.