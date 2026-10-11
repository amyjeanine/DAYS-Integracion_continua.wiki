# Cobertura

Descargué el artefacto `reportes` de la última ejecución en verde (`CI #5`), lo descomprimí y abrí
`target/site/jacoco/index.html`.

![Reporte JaCoCo de la ejecución en verde](img/10-reporte-jacoco.png)

## Lo que muestra

- Cobertura de líneas del proyecto: 97 % (33 de 34 líneas; 1 sin cubrir).
- Clase `CalculadoraNotas` (la única del paquete `edu.unisabana.dyas.notas`): 33 líneas cubiertas de 34.
- Instrucciones: 98 % (2 de 171 sin cubrir). Ramas: 93 % (1 de 16 sin cubrir). Métodos: 7 de 7.

El umbral del pipeline es del 80 % de líneas. Antes de escribir `ConceptoTest` la cobertura era de 0.73 y el
build fallaba; después subió a 97 %.

## Cómo lo leo

JaCoCo marca en verde las líneas que alguna prueba ejecutó y en rojo las que ninguna tocó. Antes de escribir
`ConceptoTest`, todo el cuerpo de `concepto()` salía en rojo, y eso era lo que arrastraba el total por debajo
del 80 %. Con las pruebas en las fronteras, cada rama del `if` quedó cubierta, salvo una rama que sigue sin
ejecutarse (el 1 de 16 de la columna *Missed Branches*).

También me sirve para ver qué falta cuando el pipeline se pone en rojo: en lugar de adivinar, abro el reporte y
miro qué líneas siguen sin color verde.

Lo que no dice el reporte es si las pruebas están bien. Eso lo discuto en la [reflexión final](Reflexion-final).
