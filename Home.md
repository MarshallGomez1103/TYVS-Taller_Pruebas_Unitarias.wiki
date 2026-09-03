# Inicio

## Taller de Pruebas Unitarias — Registraduría

En este taller se construyó y probó el método `registerVoter(Person)`. Su función es decidir si una persona puede quedar registrada como votante.

Las reglas que se validan son:

- La persona no puede ser `null`.
- El documento debe ser mayor que cero.
- La persona debe estar viva.
- La edad debe estar entre 0 y 120 años.
- Para votar debe tener 18 años o más.
- Un mismo documento no puede registrarse dos veces.

Las reglas se revisan en ese orden. Por ejemplo, si una persona tiene documento `0` y no está viva, el resultado es `INVALID`, porque primero falla el documento.

Integrante: Elioth Thomas Gomez Morales.

Código relacionado:

- [Servicio Registry](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java)
- [Pruebas unitarias](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java)
- [Pruebas con jqwik](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryPropertiesTest.java)