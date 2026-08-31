# Inicio

## Taller de Pruebas Unitarias — Registraduría

Este Wiki documenta el desarrollo y la validación del caso de uso `registerVoter(Person)` del dominio de Registraduría.

El servicio permite registrar personas como votantes y aplica reglas de negocio relacionadas con la validez de la persona, el documento de identidad, el estado de vida, la edad y la unicidad del registro.

## Alcance

Se validan las siguientes reglas:

- La persona no puede ser nula.
- El documento debe ser positivo.
- La persona debe estar viva.
- La edad debe estar entre 0 y 120 años.
- La persona debe tener al menos 18 años.
- Un documento no puede registrarse dos veces.
- Si cumple todas las reglas, el registro es válido.

## Integrante

- Elioth Thomas Gomez Morales

## Código principal

- [[Servicio Registry](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java)](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java)
- [[Pruebas unitarias](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java)](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java)
- [[Pruebas basadas en propiedades](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryPropertiesTest.java)](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryPropertiesTest.java)