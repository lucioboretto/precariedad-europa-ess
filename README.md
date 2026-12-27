# Precariedad económica en Europa después de la inflación

Práctica de Visualización de Datos (UOC), parte II. Lucio Boretto Blengino.

¿Quién vive con dificultad económica en Europa después de la inflación de 2022-2023, y cómo ha cambiado respecto a antes? Comparamos 27 países en dos momentos: 2018-2019 y 2023-2024.

## Contenido

| Archivo | Qué es |
|---|---|
| `limpieza_datos.ipynb` | Limpieza de los datos, paso a paso |
| `datos_limpios/personas_limpio.zip` | Una fila por persona encuestada (89.341 filas). Va comprimido por su tamaño |
| `datos_limpios/paises_limpio.csv` | % de precarios antes y después, cambio e inflación por país |
| `datos_limpios/perfiles_limpio.csv` | % de precarios por país, género, edad y estudios |

## Decisiones de limpieza

- **Países:** los 27 que están en las dos rondas. Quedan fuera Israel, Ucrania, Grecia, Chequia y Dinamarca.
- **Precario:** quien vive "con dificultad" o "con mucha dificultad" con los ingresos de su hogar (`hincfel` 3 o 4).
- **Ingresos:** quien no los declaró se mantiene, con el ingreso nulo.
- **Contrato:** a quien no se le preguntó aparece como "No aplica".
- **Valores imposibles:** los hogares de 0 personas y más de 50 años de estudio pasan a nulo.
- **Ponderación:** los porcentajes usan `anweight`.
- **Grupos pequeños:** los perfiles con menos de 30 personas están marcados en `grupo_pequeno`.
- **Inflación acumulada 2021-2023:** es compuesta, no la suma de los tres años. No hay datos del Reino Unido.

## Cómo ejecutarlo

1. Descargar los ficheros originales (el ESS pide registro gratuito) y guardarlos en una carpeta `datos`, con los dos zip del ESS descomprimidos cada uno en su propia carpeta:
   - [ESS11, edición 4.2](https://ess.sikt.no/en/datafile/242aaa39-3bbb-40f5-98bf-bfb1ce53d8ef/): `ESS11e04_2.zip`
   - [ESS9, edición 3.3](https://ess.sikt.no/en/datafile/b2b0bf39-176b-4eca-8d26-3c05ea83d2cb): `ESS9e03_3.zip`
   - [Eurostat, prc_hicp_ainr](https://ec.europa.eu/eurostat/databrowser/view/prc_hicp_ainr/default/table): `prc_hicp_ainr__custom_24392134_linear_2_0.csv.gz`
2. Crear una carpeta vacía `datos_limpios`, si no existe. Instalar `pandas` y `jupyter`, y ejecutar `limpieza_datos.ipynb`.

## Fuentes y licencias

- **Código:** licencia MIT (ver `LICENSE`).
- **Datos de `datos_limpios`:** derivados de la European Social Survey, rondas 9 y 11 (ESS ERIC, distribuida por Sikt), modificados según las decisiones de arriba. Se comparten con la misma licencia que los originales, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): hay que citar la fuente y no se permite el uso comercial.
- **Inflación:** Eurostat, `prc_hicp_ainr`.
