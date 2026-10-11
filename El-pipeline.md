# El pipeline

El pipeline vive en `.github/workflows/ci.yml`. Lo leí bloque por bloque y esto es lo que entendí que hace cada uno.

## Cuándo corre

```yaml
on:
  push:
  pull_request:
    branches: [main]
  workflow_dispatch:
```

Corre en cada `push` a cualquier rama y en cada Pull Request que apunte a `main`. Lo del `push` sin
filtros es lo que me dejó ver el rojo en una rama de prueba sin tocar `main`. `workflow_dispatch` es
el botón para lanzarlo a mano desde la pestaña Actions, útil cuando quiero repetir una ejecución sin
inventar un commit.

## Permisos

```yaml
permissions:
  contents: read
```

El pipeline solo puede leer el código. No necesita escribir nada en el repositorio, así que no se le da.
Es el principio de mínimo privilegio: si alguien lograra meter algo raro en el workflow, el daño posible es menor.

## Dónde corre

```yaml
runs-on: ubuntu-latest
```

Cada ejecución arranca en una máquina virtual nueva y limpia. Nada de lo que instalé en una corrida
sigue ahí en la siguiente, y por eso el pipeline tiene que instalar todo desde cero cada vez. También
por eso, si pasa en el pipeline, no depende de nada raro que yo tenga en mi computador.

## Los pasos

**Descargar el código** (`actions/checkout@v7`). El runner empieza vacío, así que lo primero es traer
el código del commit que disparó la ejecución.

**Instalar Java 17** (`actions/setup-java@v6`, con `distribution: temurin` y `cache: maven`). Deja listo el JDK
y guarda las dependencias de Maven entre ejecuciones. La primera corrida las descarga; las siguientes las
reutilizan y terminan antes.

**Compilar, probar y verificar cobertura** (`mvn -B verify`). Es el paso que importa. En una sola orden,
Maven compila, corre las pruebas con Surefire, genera el reporte de JaCoCo y revisa el umbral. Si cualquiera
de esas cosas falla, el paso falla y el pipeline queda en rojo. La `-B` es el modo batch: salida sin colores
ni barras de progreso, que se lee mejor en un log.

**Resumen de cobertura** (`if: always()`). Toma el `jacoco.csv`, suma las líneas cubiertas y las perdidas y
escribe el porcentaje en el resumen de la ejecución. Si no hay reporte (porque falló la compilación, por
ejemplo), escribe un aviso en su lugar.

**Publicar reportes** (`actions/upload-artifact@v7`, también con `if: always()`). Sube `target/surefire-reports/`
y `target/site/jacoco/` como artefacto llamado `reportes`. El `if: always()` es lo que hace que se suban
incluso cuando el build falló, que es justo cuando uno los necesita para ver qué pasó.

## Por qué el umbral está en el pom.xml

El 80 % no aparece en el YAML sino en el `pom.xml`, en la propiedad `jacoco.cobertura.minima`. La razón es que
así `mvn verify` da el mismo resultado en mi computador que en el servidor. Si el umbral estuviera solo en el
workflow, en mi máquina pasaría algo que en el pipeline fallaría.
