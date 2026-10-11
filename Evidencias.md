# Evidencias

Todas las ejecuciones son del pipeline real de mi fork. Cada una corresponde a un commit distinto, y el
historial de commits y la pestaña Actions lo muestran en orden.

![Historial completo de ejecuciones en Actions](img/08-historial-completo.png)

## 1. Primer pipeline en verde (Paso 2)

Agregué `integrantes.txt`, hice commit y push (`CI #1`). El pipeline compiló, pasó las 11 pruebas y la
cobertura estuvo por encima del 80 %.

![Ejecución en verde en la pestaña Actions](img/01-primer-verde.png)

![Log del paso de Maven con Tests run: 11 y BUILD SUCCESS](img/02-log-maven.png)

![Resumen de la ejecución con el porcentaje de cobertura](img/03-resumen-cobertura.png)

## 2. Rojo por compilación (Paso 3, fase Red de TDD)

Subí solo `NotaNecesariaTest.java`, sin implementar `notaNecesariaTercerCorte` (`CI #2`). El pipeline falló antes
de correr ninguna prueba, porque ni siquiera compila: la prueba llama a un método que no existe.

El error del log es este:

```
[ERROR] /home/runner/work/DAYS-Integracion_continua/DAYS-Integracion_continua/src/test/java/edu/unisabana/dyas/notas/NotaNecesariaTest.java:[22,43] cannot find symbol
  symbol:   method notaNecesariaTercerCorte(double,double)
  location: variable calculadora of type edu.unisabana.dyas.notas.CalculadoraNotas
[ERROR] /home/runner/work/DAYS-Integracion_continua/DAYS-Integracion_continua/src/test/java/edu/unisabana/dyas/notas/NotaNecesariaTest.java:[27,68] cannot find symbol
  symbol:   method notaNecesariaTercerCorte(double,double)
  location: variable calculadora of type edu.unisabana.dyas.notas.CalculadoraNotas
[INFO] 2 errors
```

![Ejecución en rojo y el log con cannot find symbol](img/04-rojo-compilacion.png)

## 3. Verde con la implementación (Paso 3, fase Green)

Implementé `notaNecesariaTercerCorte` y volví a subir (`CI #3`). El pipeline pasó otra vez. En la pestaña Actions
se ve el verde, el rojo y el verde seguidos, uno por cada commit.

![Historial: verde, rojo (solo la prueba) y verde (implementación)](img/06-historial-red-green.png)

Una cosa que me tocó cuidar en la implementación: el caso (3.0, 3.0) debe dar exactamente 3.0. Con `double`, el
cálculo da 3.0000000000000004 y al redondear hacia arriba a la décima se convierte en 3.1. Por eso usé
`BigDecimal` y `RoundingMode.CEILING`, igual que ya hace `calcularDefinitiva`.

## 4. Rojo por cobertura (Paso 4)

Agregué el método `concepto()` sin escribirle pruebas (`CI #4`). Todas las pruebas que ya existían siguieron
pasando (`Tests run: 16, Failures: 0, Errors: 0`), pero el pipeline quedó en rojo igual, porque la cobertura de
líneas bajó del 80 %. El mensaje de JaCoCo:

```
[WARNING] Rule violated for bundle calculadora-notas: lines covered ratio is 0.73, but expected minimum is 0.80
[ERROR] BUILD FAILURE
```

![Ejecución en rojo con las pruebas en verde y el mensaje de JaCoCo](img/07-rojo-cobertura.png)

## 5. Vuelta a verde con pruebas que verifican algo (Paso 4)

Escribí `ConceptoTest` con los valores justo en cada frontera (5.0, 4.5, 4.4, 4.0, 3.9, 3.0, 2.9, 0.0) y la
validación de rangos. Todas con `assert`, no solo para recorrer el código (`CI #5`). Ahora son 25 pruebas
(9 de `ConceptoTest`, 5 de `NotaNecesariaTest` y 11 de `CalculadoraNotasTest`) y el log termina con
`All coverage checks have been met.` y `BUILD SUCCESS`.

![Ejecución en verde después de agregar ConceptoTest](img/09-log-verde-final.png)

## 6. Rama protegida

Las cuatro ejecuciones siguientes son de la rama `prueba-rota` y del Pull Request: `CI #6` y `CI #7` (el primer
intento, que falló por compilación por un BOM) y `CI #8` y `CI #9` (ya corregido, falla la prueba). Están en
[Rama protegida](Rama-protegida).
