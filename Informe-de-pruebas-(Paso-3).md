## Resumen

- **Proyecto:** ISO2-2026-Grupo3C1.01-Testing-P3.
- **Problema:** 3, riego.
- **Paso:** 3. Implementación de los casos de prueba en JUnit 5.
- **Clase probada:** `riego.RecomendadorRiego`.
- **Método:** `recomendarRiego(humedad, temperatura, previsionLluvia, hora) -> RecomendacionRiego`.
- **Diseño de casos:** documento del Paso 2, `ISO2-2026-Grupo3C1.01-Testing-P3.pdf`.
- **Rama:** `hotfix/paso3-tests-riego` ([PR #2](https://github.com/alvarogarciaalo/ISO2-2026-Grupo3C1.01-Testing-P3/pull/2)).
- **Clase de prueba:** `src/test/java/riego/RecomendadorRiegoTest.java`.
- **Datos de los casos:**
  - `src/test/resources/riego/each-use.csv`
  - `src/test/resources/riego/pairwise.csv`
  - `src/test/resources/riego/decisiones.csv`
  - `src/test/resources/riego/mcdc.csv`

## Casos implementados

| Conjunto | Casos | Descripción |
|---|---:|---|
| Each use | 11 | Casos `EU-1` a `EU-11`. |
| Pairwise | 99 | Casos `PW01` a `PW99`. Cubren los 249 pares de valores de las 6 parejas de variables. |
| Cobertura de decisiones | 7 | Casos `DC1` a `DC7`. |
| MC/DC | 18 | Casos `M1.1` a `M5.4` y `DC5` a `DC7`. |
| Valores límite | 5 | Comprobaciones de los valores límite indicados. |
| Comprobación de hora nula | 1 | Documenta que una hora nula lanza `NullPointerException`. |

El conjunto pairwise considera:

- Humedad: 11 valores.
- Temperatura: 5 valores.
- Lluvia: 2 valores.
- Hora: 9 valores.

## Resultados de Surefire

| Métrica | Resultado |
|---|---:|
| Pruebas ejecutadas | 141 |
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

- El método no valida la humedad fuera de `[0,100]`.
- Las pruebas asumen entradas válidas.
- El anexo A, con la tabla pairwise del documento del Paso 2, no está incluido en el documento.
- Por este motivo, el conjunto pairwise de 99 casos se generó y verificó al implementar los tests.
- Los resultados esperados se calcularon con las reglas del pseudocódigo.

## Capturas

### Resultados de Surefire

![Resumen de Surefire: 141 pruebas, 0 fallos](imagenes/surefire-resumen.png)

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

**Pareja responsable del Paso 3:**

- Miguel Ángel Molina Soto (`Suter06`)
- Iván Mozos Cabañas (`ivanmc28`)
