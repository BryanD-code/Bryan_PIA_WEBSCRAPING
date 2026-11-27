# Análisis de noticias y mercado

Proyecto de recopilación y análisis de noticias financieras para estudiar su posible relación con el comportamiento del Nasdaq.

## Objetivo actual

La prioridad es entrenar y mejorar un modelo que clasifique cada noticia según su impacto esperado en el Nasdaq:

- **0 — Negativa:** la noticia podría perjudicar al Nasdaq.
- **1 — Positiva:** la noticia podría favorecer al Nasdaq.

Para ello, las noticias se etiquetan y se convierten en representaciones numéricas (*embeddings*) con `sentence-transformers` (`all-MiniLM-L6-v2`). Después, se entrena un modelo de **regresión logística** para asignar una de las dos clases a cada titular.

El objetivo es clasificar el posible tono o impacto de una noticia, no predecir con certeza el movimiento del mercado.

## Flujo de trabajo

1. Recopilar noticias financieras y guardar información como el titular, la fecha, la fuente y los activos relacionados.
2. Organizar y preparar los datos para el análisis.
3. Etiquetar las noticias como positivas o negativas para el Nasdaq.
4. Generar *embeddings* a partir de los titulares y entrenar el clasificador.
5. Evaluar el modelo y continuar afinándolo antes de ampliar el proyecto.

## Flujo del web scraping

La recopilación se realiza desde las páginas de noticias de TradingView y tiene dos recorridos: uno para noticias generales y otro para buscar noticias asociadas a una lista de activos.

### Noticias generales

En [`General/tradingview_general.ipynb`](General/tradingview_general.ipynb):

1. Se abre la página general de noticias y se localiza el contenedor que tiene el desplazamiento vertical.
2. Se hace *scroll* en incrementos, esperando a que TradingView cargue más noticias, hasta recorrer el contenido disponible.
3. De cada noticia se extraen el titular y la fecha. La fecha se interpreta y se normaliza a la zona horaria de Nueva York.
4. Se buscan los logotipos asociados a la noticia. El nombre del activo se obtiene del nombre del archivo SVG en la URL de la imagen.
5. Los resultados se guardan en un conjunto de datos con el titular, la fuente, la fecha y los activos relacionados.

### Noticias por activo

En [`PorActivo/tradingview_por_activo.ipynb`](PorActivo/tradingview_por_activo.ipynb):

1. Se abre el desplegable de búsqueda de activos, que habilita el campo de texto.
2. Un bucle recorre la lista de símbolos configurada en el cuaderno. Para cada activo, escribe el símbolo en el campo y ejecuta la búsqueda.
3. Sobre los resultados se repite el recorrido de noticias generales: desplazamiento vertical para cargar más contenido y extracción del titular, la fecha y los activos asociados.
4. Los resultados de cada búsqueda se guardan en un CSV independiente para ese activo.

## Próxima etapa: predicción del `pct_change`

Una vez afinado el clasificador, la siguiente etapa será estudiar la relación entre las noticias y el `pct_change` diario del Nasdaq. Con esos datos se podrá desarrollar y evaluar un **modelo de regresión lineal** para estimar el cambio porcentual.

Esta predicción es un objetivo futuro: la tarea principal del proyecto en esta fase es la clasificación de noticias.

## Estructura del proyecto

| Carpeta o archivo | Contenido |
| --- | --- |
| [`General/`](General/) | Recopilación de noticias generales y su conjunto de datos. |
| [`PorActivo/`](PorActivo/) | Noticias y análisis organizados por activo. |
| [`Activo/`](Activo/) | Datos históricos del Nasdaq y cuadernos relacionados con el mercado. |
| [`Desarrollo/`](Desarrollo/) | Preparación de datos, etiquetas y desarrollo del modelo. |

### Cuadernos principales

- [`General/tradingview_general.ipynb`](General/tradingview_general.ipynb): recopilación de noticias generales.
- [`PorActivo/tradingview_por_activo.ipynb`](PorActivo/tradingview_por_activo.ipynb): recopilación de noticias asociadas a activos.
- [`Desarrollo/01_uniir_csv_limpios.ipynb`](Desarrollo/01_uniir_csv_limpios.ipynb): unión y preparación de los datos.
- [`Desarrollo/02_modelo_clasificacion.ipynb`](Desarrollo/02_modelo_clasificacion.ipynb): entrenamiento y evaluación del clasificador.
- [`Activo/nasdaq.ipynb`](Activo/nasdaq.ipynb): obtención y preparación de datos del Nasdaq, incluido el `pct_change`.

## Tecnologías

- Python y Jupyter Notebook
- pandas y NumPy para manipular datos
- Selenium para automatizar la navegación y la recopilación de noticias
- scikit-learn para el preprocesamiento y la regresión logística
- Sentence Transformers para representar los titulares como *embeddings*
- TradingView como fuente de noticias

