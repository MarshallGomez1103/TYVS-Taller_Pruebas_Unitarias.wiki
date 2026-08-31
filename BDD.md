# BDD — Given, When, Then

Los escenarios BDD describen el comportamiento esperado de `registerVoter` en un lenguaje cercano a las reglas del negocio.

## Escenario: persona nula

    Given una persona nula
    When se intenta registrarla
    Then el resultado debe ser INVALID

## Escenario: documento inválido

    Given una persona viva de 25 años con documento 0
    When se intenta registrarla
    Then el resultado debe ser INVALID

## Escenario: persona no viva

    Given una persona no viva de 15 años con documento válido
    When se intenta registrarla
    Then el resultado debe ser DEAD

Este escenario demuestra el orden de evaluación: el estado de vida se valida antes que la mayoría de edad.

## Escenario: menor de edad

    Given una persona viva de 17 años con documento válido
    When se intenta registrarla
    Then el resultado debe ser UNDERAGE

## Escenario: edad válida para votar

    Given una persona viva de 18 años con documento válido y no registrado
    When se intenta registrarla
    Then el resultado debe ser VALID

## Escenario: edad superior al límite biológico

    Given una persona viva de 121 años con documento válido
    When se intenta registrarla
    Then el resultado debe ser INVALID_AGE

## Escenario: documento duplicado

    Given una persona válida que ya fue registrada con un documento
    When se intenta registrar otra persona válida con el mismo documento
    Then el primer registro debe ser VALID
    And el segundo registro debe ser DUPLICATED

## Código relacionado

- [Pruebas unitarias BDD](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java)
- [Servicio Registry](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java)