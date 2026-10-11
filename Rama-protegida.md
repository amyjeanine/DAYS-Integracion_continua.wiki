# Rama protegida

## El ruleset

En el fork creé el ruleset `proteger-main` (Settings → Rules → Rulesets → New branch ruleset) con estas opciones:

- *Enforcement status*: Active.
- *Target branches*: la rama por defecto (`main`).
- *Require a pull request before merging*: activado, con 0 aprobaciones porque el fork es solo mío.
- *Require status checks to pass*: activado, con el check `Build, pruebas y cobertura`.
- También quedaron marcadas *Restrict deletions* y *Block force pushes*, que vienen por defecto.

Ese check solo apareció en la lista de opciones después de que el pipeline corrió por primera vez en el
repositorio, así que tuve que hacer primero las ejecuciones de los pasos anteriores.

![Ruleset proteger-main activo](img/11-ruleset.png)

## El Pull Request bloqueado

Creé la rama `prueba-rota`, cambié a propósito el valor esperado de una prueba de `CalculadoraNotasTest`
(la fila 5.0, 5.0, 5.0 pasó a esperar 4.0 en vez de 5.0) y abrí un Pull Request hacia `main`. El pipeline se
puso en rojo y GitHub no me dejó hacer el merge: el botón *Merge pull request* quedó deshabilitado y los dos
checks aparecen como *Required*.

![Pull Request con los checks en rojo y el merge bloqueado](img/12-pr-bloqueado.png)

El log de esa ejecución muestra la prueba que falló:

```
[ERROR] Tests run: 11, Failures: 1, Errors: 0, Skipped: 0 <<< FAILURE! -- in edu.unisabana.dyas.notas.CalculadoraNotasTest
org.opentest4j.AssertionFailedError: expected: <4.0> but was: <5.0>
[ERROR] Tests run: 25, Failures: 1, Errors: 0, Skipped: 0
[ERROR] BUILD FAILURE
```

![Log de la prueba que falló](img/13-log-prueba-rota.png)

### Un primer intento que falló por otra razón

La primera vez que lo hice, el pipeline también se puso en rojo, pero por compilación y no por la prueba:
`illegal character: '﻿'` en la primera línea de `CalculadoraNotasTest.java`. El archivo se había guardado con
una marca BOM invisible al principio, y Java no la acepta. Restauré el archivo desde `main`, repetí el cambio de
`5.0` a `4.0` guardándolo en UTF-8 sin BOM y ahí sí falló la prueba, que era lo que quería mostrar.

## Para qué sirve

Antes de la regla, nada me impedía subir algo roto directo a `main`; dependía de que yo me acordara de
correr las pruebas. Con la regla, el pipeline hace de portero: el cambio entra solo si pasó el build, las
pruebas y la cobertura. Además, el rojo quedó en la rama `prueba-rota` y `main` siguió en verde.
