# Reflexión final

## ¿Qué diferencia hay entre un pipeline en rojo por compilación, por pruebas fallidas y por cobertura?

Son tres fallas en momentos distintos de `mvn verify`, y cada una dice algo diferente.

- **Por compilación**: el código ni siquiera se puede construir. Ocurrió cuando subí la prueba que llamaba a un
  método que todavía no existía (`cannot find symbol`). Ninguna prueba llegó a correr.
- **Por pruebas fallidas**: compila, pero alguna prueba tiene un resultado distinto al esperado. Es lo que pasó en el PR
  donde cambié el valor esperado a propósito. El error está en el comportamiento.
- **Por cobertura**: compila y todas las pruebas pasan, pero hay muy poco código verificado. Me pasó al agregar
  `concepto()` sin pruebas. Es la más traicionera, porque todo parece verde hasta que uno lee el mensaje de JaCoCo.

Lo bueno de verlas por separado es que el log me dice por dónde empezar a buscar.

## ¿Qué garantiza y qué no garantiza un 80 % de cobertura?

Garantiza que al menos el 80 % de las líneas se ejecutaron cuando corrieron las pruebas. Es un piso: evita que
entre código nuevo sin ninguna prueba.

No garantiza que esas pruebas verifiquen algo. La cobertura mide qué código se ejecutó, no qué se comprobó. Una
prueba sin ningún `assert` que llame a `concepto()` también suma líneas cubiertas, y se podría llegar al 80 %
con pruebas que no detectarían ningún error. Tampoco dice nada de los casos que nadie pensó, ni de cómo se
comporta el código en las fronteras. Por eso en `ConceptoTest` prueba cada valor justo en el límite de cada rango
(4.5, 4.0, 3.0 y el valor anterior a cada uno) en lugar de buscar solo subir el porcentaje.

## ¿Por qué el umbral de cobertura se define en el pom.xml y no en el YAML?

Porque así el resultado es el mismo en mi máquina y en el servidor. Si estuviera en el YAML, solo se aplicaría
cuando corre GitHub Actions; en mi computador `mvn verify` pasaría aunque el pipeline fuera a fallar, y me enteraría
tarde. En el `pom.xml` el umbral es parte del build, y quien corra Maven (yo, un compañero o el runner) se encuentra
con la misma regla. Además, si algún día cambian de plataforma de CI (el taller trae también la versión de GitLab),
la regla de calidad viaja con el proyecto.

## ¿Qué tendría que agregarle a este pipeline para cumplir la entrega 3 del proyecto?

El pipeline del taller es la base. Para la entrega 3 faltaría:

- Pasarlo a mi proyecto (que está en Node/Expo, no en Java), con el bloque de Node del archivo `otros-lenguajes`,
  y ejecutar ahí las pruebas unitarias y de integración del Corte 2.
- El umbral de cobertura del dominio en al menos 70 %, que rompa el build (por ejemplo `coverageThreshold` en Jest).
- Los reportes de pruebas y cobertura como artefactos, y la caché de dependencias para que el pipeline de integración
  tarde menos de 10 minutos.
- La rama `main` protegida con Pull Request obligatorio, la aprobación de otro integrante y los checks en verde,
  y el badge del pipeline en el README.
- Y, como lo dice el propio taller, lo que viene después: construcción de la imagen Docker, escaneos de seguridad
  y despliegue.

## Lo que me llevo

Que el pipeline en rojo no es un problema sino información, y que el cambio más pequeño y frecuente es el más fácil de
diagnosticar: cuando cada commit tiene su propia ejecución, sé exactamente qué lo rompió. Lo que más me sorprendió
fue que el pipeline también se puso en rojo por algo que yo no veía: un carácter invisible (un BOM) al principio de
un archivo de pruebas hizo que Java no compilara. Sin el log del pipeline me habría costado mucho más encontrarlo.
