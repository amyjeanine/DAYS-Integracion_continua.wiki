# Taller de Integración Continua con GitHub Actions

**Curso:** Diseño y Arquitectura de Software, Ingeniería Informática, Universidad de La Sabana
**Docente:** César Augusto Vega Fernández

## Integrantes

- Amy Jeanine Nossa Ramírez — amynora@unisabana.edu.co

## De qué trata este taller

La aplicación es una calculadora de la nota definitiva con tres cortes (30 %, 30 % y 40 %). Es
chiquita a propósito: lo que importa aquí no es la calculadora sino el pipeline que la rodea.
En cada commit, GitHub Actions compila el proyecto, corre las pruebas y revisa que la cobertura de
líneas llegue al 80 %. Si algo de eso falla, el pipeline se pone en rojo y, con la rama protegida,
ese cambio no puede entrar a `main`.

## Qué hay en este Wiki

- [El pipeline](El-pipeline): qué hace cada bloque del `ci.yml`.
- [Evidencias](Evidencias): las ejecuciones en verde y en rojo, con los logs.
- [Cobertura](Cobertura): el reporte de JaCoCo y qué dice.
- [Rama protegida](Rama-protegida): el ruleset y el Pull Request bloqueado.
- [Reflexión final](Reflexion-final): lo que aprendí y cómo se conecta con la entrega 3.

Repositorio: https://github.com/amyjeanine/DAYS-Integracion_continua
