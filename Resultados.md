# Resultados

## Ejecución de las pruebas

El comando `mvn clean verify` terminó correctamente con **18 pruebas**: 13 pruebas unitarias y 6 pruebas basadas en propiedades.

Las propiedades de jqwik prueban mil combinaciones por ejecución. Incluyen reglas de negocio como menor de edad, edad mayor a 120 y documento repetido; también incluyen propiedades estructurales como que el resultado no dependa de otra instancia y que nunca sea `null`.

## Cobertura con JaCoCo

- Cobertura global de instrucciones: **95 %**.
- Cobertura global de ramas: **100 %**.
- Clase `Registry`: **100 %** de instrucciones y ramas.

JaCoCo muestra qué partes del programa fueron ejecutadas por las pruebas. Las únicas líneas que no quedaron cubiertas pertenecen a getters de `Person` que no son necesarios para decidir si alguien puede votar.

<img width="1105" height="197" alt="image" src="https://github.com/user-attachments/assets/923642da-d925-4ceb-9b8f-70976740292c" />

## Pruebas de mutación con PIT

El comando `mvn test-compile org.pitest:pitest-maven:mutationCoverage` generó 24 mutaciones. Las pruebas eliminaron 22: **92 %** de mutation score. Las dos restantes quedaron sin cobertura; no hubo mutantes sobrevivientes.

PIT va un paso más allá de JaCoCo: cambia pequeñas partes del código y comprueba si una prueba nota el cambio. Por eso una cobertura alta no garantiza por sí sola que las aserciones sean buenas.

<img width="963" height="338" alt="image" src="https://github.com/user-attachments/assets/ec9f3dde-352b-416f-ba46-76bef738e3e0" />

> PIT generó 24 mutaciones. Las pruebas eliminaron 22 (92 % de mutation coverage). Las 2 restantes quedaron sin cobertura: pertenecen a código que las pruebas no ejecutan. No hubo mutantes sobrevivientes, porque los 22 mutantes ejecutados por la suite fueron detectados y eliminados (test strength: 100 %).

### Contraejemplo reducido con jqwik

En una demostración controlada, la propiedad de menores falló al esperar temporalmente `VALID`. jqwik redujo el caso a una persona viva con id `1` y edad `0`, cuyo resultado real fue `UNDERAGE`. Este caso mínimo facilita identificar que cualquier edad menor de 18 no puede registrarse como válida.

<img width="1634" height="720" alt="image" src="https://github.com/user-attachments/assets/d5efafb9-0b17-43d2-9b6a-3a45d207c071" />

### Demostración controlada de un mutante sobreviviente

Para esta demostración se deshabilitó temporalmente la prueba que verifica que una persona de 18 años es válida, y se ejecutó ese caso sin una aserción. PIT encontró un mutante sobreviviente en el límite de edad: la prueba ejecutaba el código, pero no verificaba que 18 debía devolver `VALID`.

Al restaurar `shouldAcceptAdultAt18`, la aserción `assertEquals(RegisterResult.VALID, result)` elimina ese mutante. La ejecución final restaurada vuelve a tener 92 % de mutation coverage y ningún mutante sobreviviente.

<img width="825" height="318" alt="image" src="https://github.com/user-attachments/assets/3beec29a-2160-4fc9-ab2f-9bda8f2ae7d7" />


<img width="1212" height="417" alt="image" src="https://github.com/user-attachments/assets/00021b5f-2dd1-424a-a0a4-2189d4b1e1fe" />


## Reflexión personal

1. ¿Qué escenario no cubriste y por qué?
> No escribí una prueba por ejemplo específica para una persona con Gender.UNIDENTIFIED, porque Registry no toma decisiones según el género.
2. ¿Qué defecto real o simulado te ayudaron a encontrar las pruebas?
> Las pruebas ayudaron a detectar defectos simulados como aceptar documento 0, permitir una edad negativa o registrar dos veces el mismo documento. También probar los límites 17, 18, 120 y 121 evita errores pequeños en las condiciones, por ejemplo dejar votar a alguien que todavía no cumple la edad.
3. ¿Qué cambiarías en `Registry` para que sea aún más fácil de probar?
> No cambiaría mucho más por ahora, porque ya se extrajeron constantes para la edad mínima, la edad de votación y la edad máxima. Eso hace que las condiciones sean más claras y permite probar fácilmente cada límite.