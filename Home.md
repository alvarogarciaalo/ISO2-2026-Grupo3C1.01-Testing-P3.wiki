# ISO2-2026 - Grupo 3C1.01 - Problema 3 (Recomendador de riego)

## Identificación de parejas y responsabilidades

* **Paso 1 (implementación del programa, rama `develop`):** Rodrigo Nieto de la Mata y Javier Sánchez-Bermejo Raez
* **Paso 2 (diseño de casos de prueba, ejercicio teórico):** Carlos González Navarro y Álvaro García Alonso
* **Paso 3 (implementación de las pruebas JUnit y cobertura, ramas `hotfix`):** Miguel Ángel Molina Soto e Iván Mozos Cabañas

## Documentación teórica

* **Documento de diseño de casos de prueba (PDF):** [ISO2-2026-Grupo3C1.01-Testing-P3.pdf](https://github.com/alvarogarciaalo/ISO2-2026-Grupo3C1.01-Testing-P3/blob/develop/docs/ISO2-2026-Grupo3C1.01-Testing-P3.pdf)
* **Enunciado:** [enunciado.pdf](https://github.com/alvarogarciaalo/ISO2-2026-Grupo3C1.01-Testing-P3/blob/main/docs/enunciado.pdf)

---

## Resultados de ejecución de pruebas (Maven Surefire)

Se han implementado en JUnit 5 los casos de las tablas del documento del Paso 2, más comprobaciones extra de valores límite:

| Conjunto | Casos |
|---|---:|
| Each use (`EU-1` a `EU-13`) | 13 |
| Pairwise (`PW-1` a `PW-130`) | 130 |
| Cobertura de decisiones (`DC1` a `DC7`) | 7 |
| MC/DC (conjunto consolidado) | 15 |
| Valores límite y hora nula | 6 |
| **Total** | **171** |

Resultado: **171 pruebas, 0 fallos, 0 errores, 0 omitidas** (100 % de éxito).

![Informe Surefire](imagenes/surefire-resumen.png)

---

## Informe de cobertura de código (JaCoCo)

El umbral mínimo exigido es el 80 % de líneas, y el `pom.xml` lo comprueba en `mvn verify`. La cobertura de la clase probada, `RecomendadorRiego`, es:

* **Cobertura de instrucciones:** 100 %
* **Cobertura de ramas (decisiones):** 100 % (26 de 26)
* **Cobertura de líneas:** 100 % (18 de 18)
* **Cobertura de métodos:** 100 % (4 de 4)

![Informe JaCoCo](imagenes/jacoco-resumen.png)

---

## Informes generados por Maven

Los informes completos están guardados en la carpeta `target/` de la rama [`hotfix/paso3-casos-documento-final`](https://github.com/alvarogarciaalo/ISO2-2026-Grupo3C1.01-Testing-P3/tree/hotfix/paso3-casos-documento-final/target), como en el ejemplo de la asignatura (`main` no incluye `target/`):

* Surefire: [`target/surefire-reports/`](https://github.com/alvarogarciaalo/ISO2-2026-Grupo3C1.01-Testing-P3/tree/hotfix/paso3-casos-documento-final/target/surefire-reports) y [`target/reports/surefire.html`](https://github.com/alvarogarciaalo/ISO2-2026-Grupo3C1.01-Testing-P3/blob/hotfix/paso3-casos-documento-final/target/reports/surefire.html)
* JaCoCo: [`target/site/jacoco/`](https://github.com/alvarogarciaalo/ISO2-2026-Grupo3C1.01-Testing-P3/tree/hotfix/paso3-casos-documento-final/target/site/jacoco) (`index.html`, `jacoco.csv` y `jacoco.xml`)

---

## Informe completo

El detalle de los casos, los valores límite, la comprobación de los resultados esperados, todas las capturas y cómo ejecutar las pruebas está en [Informe de pruebas (Paso 3)](Informe-de-pruebas-(Paso-3)).
