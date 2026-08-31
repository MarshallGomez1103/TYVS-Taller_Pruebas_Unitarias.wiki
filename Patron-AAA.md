# Patron AAA
Las pruebas unitarias del proyecto siguen el patrón </span><strong><span>AAA</span></strong><span> para separar con claridad la preparación del escenario, la ejecución de la acción y la validación del resultado.</span></p>
Etapa | Propósito
-- | --
Arrange | Preparar los objetos y datos necesarios para el caso.
Act | Ejecutar registerVoter.
Assert | Comparar el resultado real con el resultado esperado.

<h2><span>Ejemplo: persona de edad cero</span></h2><pre><code><span>@Test
@DisplayName("Una persona viva de 0 anios se rechaza con UNDERAGE")
void shouldReturnUnderageWhenAgeIsZero() {
    // Arrange
    Person person = new Person("Bebe", 9, 0, Gender.MALE, true);

    // Act
    RegisterResult result = registry.registerVoter(person);

    // Assert
    assertEquals(RegisterResult.UNDERAGE, result);
}</span></code></pre><p><span>En este caso, la persona tiene documento válido y está viva. La edad </span><code><span>0</span></code><span> es biológicamente posible, pero es menor que la edad mínima de votación; por ello el resultado esperado es </span><code><span>UNDERAGE</span></code><span>.</span></p><h2><span>Pautas aplicadas</span></h2><ul><li><p><span>Se crea un </span><code><span>Registry</span></code><span> nuevo antes de cada prueba mediante </span><code><span>@BeforeEach</span></code><span>, evitando que una prueba afecte a otra.</span></p></li><li><p><span>Cada prueba usa datos explícitos y representativos de la regla que se quiere validar.</span></p></li><li><p><span>Las aserciones comprueban el valor exacto de </span><code><span>RegisterResult</span></code><span>.</span></p></li><li><p><span>Los métodos de prueba tienen nombres que describen el comportamiento esperado.</span></p></li></ul><h2><span>Código relacionado</span></h2><ul><li><p><a href="https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java"><span>RegistryTest</span></a></p></li><li><p><a href="https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java"><span>Registry</span></a></p></li></ul></body></html># Patrón AAA

Las pruebas unitarias del proyecto siguen el patrón **AAA** para separar con claridad la preparación del escenario, la ejecución de la acción y la validación del resultado.

| Etapa | Propósito |
|---|---|
| **Arrange** | Preparar los objetos y datos necesarios para el caso. |
| **Act** | Ejecutar `registerVoter`. |
| **Assert** | Comparar el resultado real con el resultado esperado. |

## Ejemplo: persona de edad cero

```java
@Test
@DisplayName("Una persona viva de 0 anios se rechaza con UNDERAGE")
void shouldReturnUnderageWhenAgeIsZero() {
    // Arrange
    Person person = new Person("Bebe", 9, 0, Gender.MALE, true);

    // Act
    RegisterResult result = registry.registerVoter(person);

    // Assert
    assertEquals(RegisterResult.UNDERAGE, result);
}
```

En este caso, la persona tiene documento válido y está viva. La edad `0` es biológicamente posible, pero es menor que la edad mínima de votación; por ello el resultado esperado es `UNDERAGE`.

## Pautas aplicadas

- Se crea un `Registry` nuevo antes de cada prueba mediante `@BeforeEach`, evitando que una prueba afecte a otra.
- Cada prueba usa datos explícitos y representativos de la regla que se quiere validar.
- Las aserciones comprueban el valor exacto de `RegisterResult`.
- Los métodos de prueba tienen nombres que describen el comportamiento esperado.

## Código relacionado

- [[RegistryTest](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java)](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/[Registry](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java)Test.java)
- [Registry](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java)