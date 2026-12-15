## Resumen

- **Proyecto:** ISO2-2026-Grupo3C1.01-Testing-P3.
- **Problema:** 3, riego.
- **Paso:** 3. Implementación de los casos de prueba en JUnit 5.
- **Clase probada:** `riego.RecomendadorRiego`.
- **Método:** `recomendarRiego(humedad, temperatura, previsionLluvia, hora) -> RecomendacionRiego`.
- **Diseño de casos:** documento del Paso 2, [ISO2-2026-Grupo3C1.01-Testing-P3.pdf](https://github.com/alvarogarciaalo/ISO2-2026-Grupo3C1.01-Testing-P3/blob/develop/docs/ISO2-2026-Grupo3C1.01-Testing-P3.pdf).
- **Ramas:** `hotfix/paso3-tests-riego` ([PR #2](https://github.com/alvarogarciaalo/ISO2-2026-Grupo3C1.01-Testing-P3/pull/2) y [#3](https://github.com/alvarogarciaalo/ISO2-2026-Grupo3C1.01-Testing-P3/pull/3)) y `hotfix/paso3-casos-documento-final` ([PR #4](https://github.com/alvarogarciaalo/ISO2-2026-Grupo3C1.01-Testing-P3/pull/4) y [#5](https://github.com/alvarogarciaalo/ISO2-2026-Grupo3C1.01-Testing-P3/pull/5)), fusionadas en `develop` y en `main`.
- **Clase de prueba:** `src/test/java/riego/RecomendadorRiegoTest.java`.
- **Datos de los casos:**
  - `src/test/resources/riego/each-use.csv`
  - `src/test/resources/riego/pairwise.csv`
  - `src/test/resources/riego/decisiones.csv`
  - `src/test/resources/riego/mcdc.csv`

## Casos implementados

Los casos son los de las tablas del documento del Paso 2. Cada fila de las tablas es una fila de los CSV, con el mismo identificador.

| Conjunto | Casos | Descripción |
|---|---:|---|
| Each use | 13 | Casos `EU-1` a `EU-13`. |
| Pairwise | 130 | Casos `PW-1` a `PW-130`. Cubren los 301 pares de valores de las 6 parejas de variables. |
| Cobertura de decisiones | 7 | Casos `DC1` a `DC7`. |
| MC/DC | 15 | Conjunto consolidado: `M1.1` a `M5.4`, sin `M3.1`. |
| Valores límite | 5 | Comprobaciones extra de los valores límite indicados. |
| Comprobación de hora nula | 1 | Comprobación extra de que una hora nula lanza `NullPointerException`. |

El conjunto pairwise considera:

- Humedad: 13 valores.
- Temperatura: 5 valores.
- Lluvia: 2 valores.
- Hora: 10 valores, incluida la hora nula.

Los casos con hora nula esperan `NullPointerException`, como indican las tablas del documento.

## Resultados de Surefire

| Métrica | Resultado |
|---|---:|
| Pruebas ejecutadas | 171 |
| Fallos | 0 |
| Errores | 0 |
| Omitidas | 0 |

## Cobertura JaCoCo

| Clase | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas | Cobertura de ramas | Métodos |
|---|---:|---:|---:|---:|---:|
| `RecomendadorRiego` | 18/18 | 100 % | 26/26 | 100 % | 4/4 |
| `RecomendacionRiego` | 7/7 | 100 % | — (sin ramas) | — | 1/1 |

El umbral configurado en el `pom` es del 80 % de líneas. El umbral se cumple.

## Valores límite y comprobaciones extra

Se implementaron 5 pruebas de valores límite:

- `15:59` y `16:00`.
- `11:59` y `12:00`.
- Humedad `40` y `40.1`.
- Temperatura `25` y `25.1`.
- Humedad `60` y `60.1`, con `4.9` grados.

También se implementó una prueba que documenta que una hora nula lanza `NullPointerException`.

Se cambiaron manualmente 5 operadores del código:

- `>60` a `>=60`.
- `<=25` a `<25`.
- `<20` a `<=20`.
- Inclusión del fin de franja.
- `<10` a `<=10`.

Las pruebas detectaron los 5 cambios.

## Observaciones

- Antes de implementarlos se comprobaron los resultados esperados de las 165 filas de las tablas con las reglas del pseudocódigo: todos coinciden.
- También se comprobó que los 130 casos pairwise cubren los 301 pares de valores.
- El método no valida la humedad fuera de `[0,100]`; los valores `-10` y `110` del documento se prueban con el comportamiento actual.
- Con una hora nula y humedad mayor que 60 con temperatura menor que 5, el método devuelve `DRENAJE_DE_EMERGENCIA` antes de usar la hora.

## Capturas

### Resultados de Surefire

![Resumen de Surefire: 171 pruebas, 0 fallos](imagenes/surefire-resumen.png)

### Cobertura JaCoCo del proyecto

![Resumen de JaCoCo del proyecto](imagenes/jacoco-resumen.png)

### Cobertura JaCoCo de RecomendadorRiego

![Cobertura de RecomendadorRiego por método](imagenes/jacoco-recomendador.png)

### Código cubierto

![Código de RecomendadorRiego coloreado por JaCoCo](imagenes/jacoco-codigo.png)

## Cómo ejecutar

Ejecutar:

```bash
mvn clean verify
```

- Informe JaCoCo: `target/site/jacoco/index.html`
- Resultados de Surefire: `target/surefire-reports`

Los informes de la última ejecución están subidos en la carpeta [`target/`](https://github.com/alvarogarciaalo/ISO2-2026-Grupo3C1.01-Testing-P3/tree/hotfix/paso3-casos-documento-final/target) de la rama `hotfix/paso3-casos-documento-final`.

**Pareja responsable del Paso 3:**

- Miguel Ángel Molina Soto (`Suter06`)
- Iván Mozos Cabañas (`ivanmc28`)
