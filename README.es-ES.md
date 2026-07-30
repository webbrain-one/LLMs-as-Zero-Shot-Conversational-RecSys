

# Modelos de Lenguaje Grande como Recomendadores Conversacionales Zero-Shot

![intro](img/intro.jpg)

Estos son los datos de evaluación y los resultados de los Modelos de Lenguaje Grande (LLMs, por sus siglas en inglés) de nuestro artículo en CIKM'23:

**Large Language Models as Zero-Shot Conversational Recommenders**, Zhankui He*, Zhouhang Xie*, Rahul Jha, Harald Steck, Dawen Liang, Yesu Feng, Bodhisattwa Majumder, Nathan Kallus, Julian McAuley, Conference on Information and Knowledge Management, CIKM'23. * denota contribución igualitaria.

Por favor, consulte la [versión en arxiv](https://arxiv.org/pdf/2308.10053.pdf) de este artículo, donde actualizaremos información más detallada que la versión de CIKM'23. **Este es un trabajo de la colaboración UCSD-Netflix.**

Por favor, contacte a [Zhankui He](https://aaronheee.github.io) si tiene alguna pregunta, ¡gracias!

## Conjunto de Datos

### Advertencia

⚠️ **Tenga en cuenta que las conversaciones procesadas a partir de datos sin procesar de Reddit pueden incluir contenido que no es del todo favorable para una experiencia positiva (por ejemplo, discurso tóxico). Ejercita precaución y discreción al utilizar esta información.**

### Datos de Prueba para Nuestro Artículo

Hemos cargado los datos de prueba en la carpeta `data/`, los cuales pueden utilizarse para formar el prompt (solicitud) para consultar diferentes LLMs. Los conjuntos de datos `inspired` y `redial` se adaptan de los datos proporcionados por [`CRSLab`](https://github.com/RUCAIBox/CRSLab/tree/main), donde agregamos algunos campos de datos adicionales como `is_user`.

| Nombre del Archivo | Descripción | Ejemplo |
| -- | -- | -- |
|  `entity2id.json`  |  El mapeo de los nombres de películas (en formato `DBPedia` o `IMDB`) a IDs de elementos. |  `{"<http://dbpedia.org/resource/Hoffa_(film)>": 0}`  |
|  `item_ids.json`  | Una lista de todos los IDs de elementos.   |  `[0, 2049, 16388, 12292, 6, 4109, ...]` |
|  `test.json`  |  Contexto conversacional (en el campo `input`) y elemento de recomendación objetivo (en el campo `rec`)  |  `{"input": "System: How did you like Hustlers? It definitely has the drama aspect...\n User: I liked it ..." "rec": [9722]}`  |
|  `test_p2.json`  |  Similar a `test.json`, pero solo utilizamos películas mencionadas históricamente. P2 significa **"Placeholder 2"**  |  `{"input": "System: Hustlers\n User:" "rec": [9722]}`  |
|  `test_p3.json`  |  Similar a `test.json`, pero utilizamos texto conversacional histórico sin mencionar películas. P3 significa **"Placeholder 3"**  |  `{"input": "System: How did you like ? It definitely has the drama aspect...\n User: I liked it ..." "rec": [9722]}`  |
|  `test_p4.json`  |  Similar a `test.json`, pero utilizamos texto conversacional histórico con películas mencionadas aleatoriamente. P4 significa **"Placeholder 4"**  |  `{"input": "System: How did you like Titanic? It definitely has the drama aspect...\n User: I liked it ..." "rec": [9722]}`  |
|  `test_raw.json`  |  Archivo de datos sin procesar similar a los archivos proporcionados en [`CRSLab`](https://github.com/RUCAIBox/CRSLab/tree/main)  |  `{"context": ["", ... "the last movie i saw in the theater was Hustlers . I generally like comedy, drama and documentaries"], "resp": "How did you like Hustlers? ...", "rec": [9722], "entity": [9722, 15748], "prev_entity": [15748, 17158, 8683, 8881, 16785, 9722], "dialog_id": "test_0", "turn_id": "test_4", "is_user": 0, "entity_name": ["drama", "Hustlers"]}`  |

Disponemos de los datos de entrenamiento, validación y prueba de estos tres conjuntos en el Hugging Face Datasets Hub. Por favor, consulte [`inspired_cikm`](https://huggingface.co/datasets/ZhankuiHe/inspired_cikm), [`redial_cikm`](https://huggingface.co/datasets/ZhankuiHe/redial_cikm) y [`reddit_cikm`](https://huggingface.co/datasets/ZhankuiHe/reddit_cikm).

### Versión Completa del Conjunto de Datos `Reddit-Movie`

Hemos cargado los datos sin procesar (`Reddit-Movie-raw`) y procesados de recomendación conversacional en el dominio de películas de un año (`Reddit-Movie-small-V1`) y diez años (`Reddit-Movie-large-V1`) desde [Reddit](https://www.reddit.com/) al [hub de datasets de Hugging Face](https://huggingface.co/datasets). Este conjunto de datos se procesa desde el volcado (dump) de Reddit en [pushshift.io](https://pushshift.io) y es solo para uso de investigación.

| Nombre de los Datos | Tamaño de los Datos | Rango de Tiempo | 
| -- | -- | -- |
| [`Reddit-Movie-raw`](https://huggingface.co/datasets/ZhankuiHe/reddit_movie_raw) | 2.81GB | Enero 2012 - Diciembre 2022 |
| [`Reddit-Movie-small-V1`](https://huggingface.co/datasets/ZhankuiHe/reddit_movie_small_v1) | 510MB | Enero 2022 - Diciembre 2022 |
| [`Reddit-Movie-large-V1`](https://huggingface.co/datasets/ZhankuiHe/reddit_movie_large_v1) | 2.35GB | Enero 2012 - Diciembre 2022 |

**NOTA:** A diferencia de los conjuntos de datos anteriores de recomendación conversacional obtenidos por crowdsourcing, nuestro conjunto de datos `Reddit-Movie` se construyó mediante la extracción (mining) de datos web. Por lo tanto, contiene ruido y requiere esfuerzo para la limpieza de datos, como el *reconocimiento de entidades nombradas* y la *vinculación de entidades*. Por eso usamos `V1` para destacar que esta versión procesada es la primera. **¡Bienvenidos a contribuir con versiones procesadas más limpias (como `V2`) en el futuro!**

## Resultados de LLMs

### Resultados Generados

Aquí, `text` hace referencia al archivo de texto generado y películas predichas extraídas; `r*` denota los resultados con diferentes postprocesamientos como se indica a continuación:

| Tipo de Resultado | ¿Elementos OOV Filtrados? | ¿Elementos Vistos Filtrados? | 
| -- | -- | -- |
| `r1` | ❌ | ❌ | 
| `r2` | ❌ | ✅ | 
| `r3` | ✅ | ❌ | 
| `r4` | ✅ | ✅ | 

Los "Elementos OOV" (Out-Of-Vocabulary) son aquellos fuera del vocabulario, es decir, los que no son válidos en el conjunto de candidatos predefinido. Podemos filtrar los elementos OOV generados o no. Además, los "Elementos Vistos" son los que ya se mencionaron en la conversación actual, lo cual se relaciona con el hallazgo de **"Los elementos repetidos pueden ser atajos"** en nuestro artículo.

Proporcionamos los resultados en los conjuntos de datos `inspired`, `redial` y `reddit`:

| LLMs en `inspired` | General | Placeholder 2 | Placeholder 3 | Placeholder 4 | 
| -- | -- | -- | -- | -- |
| [`GPT-4`](https://platform.openai.com/docs/models/gpt-4) | [text](./src/gpt-4/general/intermediate/inspired/extracted.jsonl), [r1](./src/gpt-4/general/intermediate/inspired/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-4/general/intermediate/inspired/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-4/general/intermediate/inspired/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-4/general/intermediate/inspired/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-4/p2/intermediate/inspired/extracted.jsonl), [r1](./src/gpt-4/p2/intermediate/inspired/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-4/p2/intermediate/inspired/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-4/p2/intermediate/inspired/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-4/p2/intermediate/inspired/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-4/p3/intermediate/inspired/extracted.jsonl), [r1](./src/gpt-4/p3/intermediate/inspired/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-4/p3/intermediate/inspired/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-4/p3/intermediate/inspired/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-4/p3/intermediate/inspired/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-4/p4/intermediate/inspired/extracted.jsonl), [r1](./src/gpt-4/p4/intermediate/inspired/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-4/p4/intermediate/inspired/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-4/p4/intermediate/inspired/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-4/p4/intermediate/inspired/filtered_True_exclude_seen_True/summary.csv) |
| [`GPT-3.5-turbo`](https://platform.openai.com/docs/models/gpt-3-5) | [text](./src/gpt-3.5-turbo/general/intermediate/inspired/extracted.jsonl), [r1](./src/gpt-3.5-turbo/general/intermediate/inspired/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-3.5-turbo/general/intermediate/inspired/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-3.5-turbo/general/intermediate/inspired/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-3.5-turbo/general/intermediate/inspired/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-3.5-turbo/p2/intermediate/inspired/extracted.jsonl), [r1](./src/gpt-3.5-turbo/p2/intermediate/inspired/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-3.5-turbo/p2/intermediate/inspired/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-3.5-turbo/p2/intermediate/inspired/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-3.5-turbo/p2/intermediate/inspired/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-3.5-turbo/p3/intermediate/inspired/extracted.jsonl), [r1](./src/gpt-3.5-turbo/p3/intermediate/inspired/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-3.5-turbo/p3/intermediate/inspired/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-3.5-turbo/p3/intermediate/inspired/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-3.5-turbo/p3/intermediate/inspired/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-3.5-turbo/p4/intermediate/inspired/extracted.jsonl), [r1](./src/gpt-3.5-turbo/p3/intermediate/inspired/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-3.5-turbo/p4/intermediate/inspired/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-3.5-turbo/p4/intermediate/inspired/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-3.5-turbo/p4/intermediate/inspired/filtered_True_exclude_seen_True/summary.csv) | 
| [`Vicuna-13B`](https://lmsys.org/blog/2023-03-30-vicuna/) | [text](./src/vicuna/general/intermediate/inspired/extracted.jsonl), [r1](./src/vicuna/general/intermediate/inspired/filtered_False_exclude_seen_False/summary.csv), [r2](./src/vicuna/general/intermediate/inspired/filtered_False_exclude_seen_True/summary.csv), [r3](./src/vicuna/general/intermediate/inspired/filtered_True_exclude_seen_False/summary.csv), [r4](./src/vicuna/general/intermediate/inspired/filtered_True_exclude_seen_True/summary.csv) | [text](./src/vicuna/p2/intermediate/inspired/extracted.jsonl), [r1](./src/vicuna/p2/intermediate/inspired/filtered_False_exclude_seen_False/summary.csv), [r2](./src/vicuna/p2/intermediate/inspired/filtered_False_exclude_seen_True/summary.csv), [r3](./src/vicuna/p2/intermediate/inspired/filtered_True_exclude_seen_False/summary.csv), [r4](./src/vicuna/p2/intermediate/inspired/filtered_True_exclude_seen_True/summary.csv) | [text](./src/vicuna/p3/intermediate/inspired/extracted.jsonl), [r1](./src/vicuna/p3/intermediate/inspired/filtered_False_exclude_seen_False/summary.csv), [r2](./src/vicuna/p3/intermediate/inspired/filtered_False_exclude_seen_True/summary.csv), [r3](./src/vicuna/p3/intermediate/inspired/filtered_True_exclude_seen_False/summary.csv), [r4](./src/vicuna/p3/intermediate/inspired/filtered_True_exclude_seen_True/summary.csv) | [text](./src/vicuna/p4/intermediate/inspired/extracted.jsonl), [r1](./src/vicuna/p3/intermediate/inspired/filtered_False_exclude_seen_False/summary.csv), [r2](./src/vicuna/p4/intermediate/inspired/filtered_False_exclude_seen_True/summary.csv), [r3](./src/vicuna/p4/intermediate/inspired/filtered_True_exclude_seen_False/summary.csv), [r4](./src/vicuna/p4/intermediate/inspired/filtered_True_exclude_seen_True/summary.csv) | 
| [`BAIZE-V2`](https://huggingface.co/project-baize/baize-v2-13b) | [text](./src/baize/general/intermediate/inspired/extracted.jsonl), [r1](./src/vicuna/general/intermediate/inspired/filtered_False_exclude_seen_False/summary.csv), [r2](./src/vicuna/general/intermediate/inspired/filtered_False_exclude_seen_True/summary.csv), [r3](./src/vicuna/general/intermediate/inspired/filtered_True_exclude_seen_False/summary.csv), [r4](./src/vicuna/general/intermediate/inspired/filtered_True_exclude_seen_True/summary.csv) | -- | -- | -- |



| LLMs en `redial` | General | Placeholder 2 | Placeholder 3 | Placeholder 4 | 
| -- | -- | -- | -- | -- |
| [`GPT-4`](https://platform.openai.com/docs/models/gpt-4) | [text](./src/gpt-4/general/intermediate/redial/extracted.jsonl), [r1](./src/gpt-4/general/intermediate/redial/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-4/general/intermediate/redial/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-4/general/intermediate/redial/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-4/general/intermediate/redial/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-4/p2/intermediate/redial/extracted.jsonl), [r1](./src/gpt-4/p2/intermediate/redial/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-4/p2/intermediate/redial/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-4/p2/intermediate/redial/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-4/p2/intermediate/redial/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-4/p3/intermediate/redial/extracted.jsonl), [r1](./src/gpt-4/p3/intermediate/redial/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-4/p3/intermediate/redial/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-4/p3/intermediate/redial/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-4/p3/intermediate/redial/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-4/p4/intermediate/redial/extracted.jsonl), [r1](./src/gpt-4/p4/intermediate/redial/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-4/p4/intermediate/redial/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-4/p4/intermediate/redial/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-4/p4/intermediate/redial/filtered_True_exclude_seen_True/summary.csv) |
| [`GPT-3.5-turbo`](https://platform.openai.com/docs/models/gpt-3-5) | [text](./src/gpt-3.5-turbo/general/intermediate/redial/extracted.jsonl), [r1](./src/gpt-3.5-turbo/general/intermediate/redial/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-3.5-turbo/general/intermediate/redial/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-3.5-turbo/general/intermediate/redial/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-3.5-turbo/general/intermediate/redial/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-3.5-turbo/p2/intermediate/redial/extracted.jsonl), [r1](./src/gpt-3.5-turbo/p2/intermediate/redial/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-3.5-turbo/p2/intermediate/redial/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-3.5-turbo/p2/intermediate/redial/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-3.5-turbo/p2/intermediate/redial/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-3.5-turbo/p3/intermediate/redial/extracted.jsonl), [r1](./src/gpt-3.5-turbo/p3/intermediate/redial/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-3.5-turbo/p3/intermediate/redial/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-3.5-turbo/p3/intermediate/redial/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-3.5-turbo/p3/intermediate/redial/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-3.5-turbo/p4/intermediate/redial/extracted.jsonl), [r1](./src/gpt-3.5-turbo/p3/intermediate/redial/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-3.5-turbo/p4/intermediate/redial/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-3.5-turbo/p4/intermediate/redial/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-3.5-turbo/p4/intermediate/redial/filtered_True_exclude_seen_True/summary.csv) | 
| [`Vicuna-13B`](https://lmsys.org/blog/2023-03-30-vicuna/) | [text](./src/vicuna/general/intermediate/redial/extracted.jsonl), [r1](./src/vicuna/general/intermediate/redial/filtered_False_exclude_seen_False/summary.csv), [r2](./src/vicuna/general/intermediate/redial/filtered_False_exclude_seen_True/summary.csv), [r3](./src/vicuna/general/intermediate/redial/filtered_True_exclude_seen_False/summary.csv), [r4](./src/vicuna/general/intermediate/redial/filtered_True_exclude_seen_True/summary.csv) | [text](./src/vicuna/p2/intermediate/redial/extracted.jsonl), [r1](./src/vicuna/p2/intermediate/redial/filtered_False_exclude_seen_False/summary.csv), [r2](./src/vicuna/p2/intermediate/redial/filtered_False_exclude_seen_True/summary.csv), [r3](./src/vicuna/p2/intermediate/redial/filtered_True_exclude_seen_False/summary.csv), [r4](./src/vicuna/p2/intermediate/redial/filtered_True_exclude_seen_True/summary.csv) | [text](./src/vicuna/p3/intermediate/redial/extracted.jsonl), [r1](./src/vicuna/p3/intermediate/redial/filtered_False_exclude_seen_False/summary.csv), [r2](./src/vicuna/p3/intermediate/redial/filtered_False_exclude_seen_True/summary.csv), [r3](./src/vicuna/p3/intermediate/redial/filtered_True_exclude_seen_False/summary.csv), [r4](./src/vicuna/p3/intermediate/redial/filtered_True_exclude_seen_True/summary.csv) | [text](./src/vicuna/p4/intermediate/redial/extracted.jsonl), [r1](./src/vicuna/p3/intermediate/redial/filtered_False_exclude_seen_False/summary.csv), [r2](./src/vicuna/p4/intermediate/redial/filtered_False_exclude_seen_True/summary.csv), [r3](./src/vicuna/p4/intermediate/redial/filtered_True_exclude_seen_False/summary.csv), [r4](./src/vicuna/p4/intermediate/redial/filtered_True_exclude_seen_True/summary.csv) | 
| [`BAIZE-V2`](https://huggingface.co/project-baize/baize-v2-13b) | [text](./src/baize/general/intermediate/redial/extracted.jsonl), [r1](./src/vicuna/general/intermediate/redial/filtered_False_exclude_seen_False/summary.csv), [r2](./src/vicuna/general/intermediate/redial/filtered_False_exclude_seen_True/summary.csv), [r3](./src/vicuna/general/intermediate/redial/filtered_True_exclude_seen_False/summary.csv), [r4](./src/vicuna/general/intermediate/redial/filtered_True_exclude_seen_True/summary.csv) | -- | -- | -- |



| LLMs en `reddit` | General | Placeholder 2 | Placeholder 3 | Placeholder 4 | 
| -- | -- | -- | -- | -- |
| [`GPT-4`](https://platform.openai.com/docs/models/gpt-4) | [text](./src/gpt-4/general/intermediate/reddit/extracted.jsonl), [r1](./src/gpt-4/general/intermediate/reddit/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-4/general/intermediate/reddit/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-4/general/intermediate/reddit/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-4/general/intermediate/reddit/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-4/p2/intermediate/reddit/extracted.jsonl), [r1](./src/gpt-4/p2/intermediate/reddit/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-4/p2/intermediate/reddit/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-4/p2/intermediate/reddit/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-4/p2/intermediate/reddit/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-4/p3/intermediate/reddit/extracted.jsonl), [r1](./src/gpt-4/p3/intermediate/reddit/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-4/p3/intermediate/reddit/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-4/p3/intermediate/reddit/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-4/p3/intermediate/reddit/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-4/p4/intermediate/reddit/extracted.jsonl), [r1](./src/gpt-4/p4/intermediate/reddit/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-4/p4/intermediate/reddit/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-4/p4/intermediate/reddit/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-4/p4/intermediate/reddit/filtered_True_exclude_seen_True/summary.csv) |
| [`GPT-3.5-turbo`](https://platform.openai.com/docs/models/gpt-3-5) | [text](./src/gpt-3.5-turbo/general/intermediate/reddit/extracted.jsonl), [r1](./src/gpt-3.5-turbo/general/intermediate/reddit/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-3.5-turbo/general/intermediate/reddit/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-3.5-turbo/general/intermediate/reddit/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-3.5-turbo/general/intermediate/reddit/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-3.5-turbo/p2/intermediate/reddit/extracted.jsonl), [r1](./src/gpt-3.5-turbo/p2/intermediate/reddit/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-3.5-turbo/p2/intermediate/reddit/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-3.5-turbo/p2/intermediate/reddit/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-3.5-turbo/p2/intermediate/reddit/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-3.5-turbo/p3/intermediate/reddit/extracted.jsonl), [r1](./src/gpt-3.5-turbo/p3/intermediate/reddit/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-3.5-turbo/p3/intermediate/reddit/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-3.5-turbo/p3/intermediate/reddit/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-3.5-turbo/p3/intermediate/reddit/filtered_True_exclude_seen_True/summary.csv) | [text](./src/gpt-3.5-turbo/p4/intermediate/reddit/extracted.jsonl), [r1](./src/gpt-3.5-turbo/p3/intermediate/reddit/filtered_False_exclude_seen_False/summary.csv), [r2](./src/gpt-3.5-turbo/p4/intermediate/reddit/filtered_False_exclude_seen_True/summary.csv), [r3](./src/gpt-3.5-turbo/p4/intermediate/reddit/filtered_True_exclude_seen_False/summary.csv), [r4](./src/gpt-3.5-turbo/p4/intermediate/reddit/filtered_True_exclude_seen_True/summary.csv) | 
| [`Vicuna-13B`](https://lmsys.org/blog/2023-03-30-vicuna/) | [text](./src/vicuna/general/intermediate/reddit/extracted.jsonl), [r1](./src/vicuna/general/intermediate/reddit/filtered_False_exclude_seen_False/summary.csv), [r2](./src/vicuna/general/intermediate/reddit/filtered_False_exclude_seen_True/summary.csv), [r3](./src/vicuna/general/intermediate/reddit/filtered_True_exclude_seen_False/summary.csv), [r4](./src/vicuna/general/intermediate/reddit/filtered_True_exclude_seen_True/summary.csv) | [text](./src/vicuna/p2/intermediate/reddit/extracted.jsonl), [r1](./src/vicuna/p2/intermediate/reddit/filtered_False_exclude_seen_False/summary.csv), [r2](./src/vicuna/p2/intermediate/reddit/filtered_False_exclude_seen_True/summary.csv), [r3](./src/vicuna/p2/intermediate/reddit/filtered_True_exclude_seen_False/summary.csv), [r4](./src/vicuna/p2/intermediate/reddit/filtered_True_exclude_seen_True/summary.csv) | [text](./src/vicuna/p3/intermediate/reddit/extracted.jsonl), [r1](./src/vicuna/p3/intermediate/reddit/filtered_False_exclude_seen_False/summary.csv), [r2](./src/vicuna/p3/intermediate/reddit/filtered_False_exclude_seen_True/summary.csv), [r3](./src/vicuna/p3/intermediate/reddit/filtered_True_exclude_seen_False/summary.csv), [r4](./src/vicuna/p3/intermediate/reddit/filtered_True_exclude_seen_True/summary.csv) | [text](./src/vicuna/p4/intermediate/reddit/extracted.jsonl), [r1](./src/vicuna/p3/intermediate/reddit/filtered_False_exclude_seen_False/summary.csv), [r2](./src/vicuna/p4/intermediate/reddit/filtered_False_exclude_seen_True/summary.csv), [r3](./src/vicuna/p4/intermediate/reddit/filtered_True_exclude_seen_False/summary.csv), [r4](./src/vicuna/p4/intermediate/reddit/filtered_True_exclude_seen_True/summary.csv) | 
| [`BAIZE-V2`](https://huggingface.co/project-baize/baize-v2-13b) | [text](./src/baize/general/intermediate/reddit/extracted.jsonl), [r1](./src/vicuna/general/intermediate/reddit/filtered_False_exclude_seen_False/summary.csv), [r2](./src/vicuna/general/intermediate/reddit/filtered_False_exclude_seen_True/summary.csv), [r3](./src/vicuna/general/intermediate/reddit/filtered_True_exclude_seen_False/summary.csv), [r4](./src/vicuna/general/intermediate/reddit/filtered_True_exclude_seen_True/summary.csv) | -- | -- | -- |


### Scripts de Generación

Proporcionamos los scripts para que puedan generar los resultados por su cuenta.

#### Para LLMs de OpenAI (`GPT-4` y `GPT-3.5-turbo`)

1. Instale las dependencias relacionadas

    ```bash
    pip install openai
    pip install jsonargparse
    pip install tqdm
    ```

2. Cree un archivo de configuración YAML. Aquí un ejemplo de `src/gpt-3.5-turbo/general/inspired_config.yaml`

    ```bash
    cat src/gpt-3.5-turbo/general/inspired_config.yaml
    ```

    ```yaml
    from_json: ../data/inspired/test.jsonl
    to_json: gpt-3.5-turbo/general/inspired_test.jsonl
    prompt: "Pretend you are a movie recommender system. \n I will give you a conversation between a user and you (a recommender system). Based on the conversation, you reply me with 20 recommendations without extra sentences.\n Here is the conversation: {}"
    model: gpt-3.5-turbo
    temperature: 0.0
    max_tokens: 512
    n_threads: 10
    n_print: 100 # print the progress after n samples
    n_samples: -1 # how many samples in `from_json` to query, set -1 means all samples
    ```

3. Cree un `${YOUR_DIR}/config.yaml` similar a `src/gpt-3.5-turbo/general/inspired_config.yaml` con sus argumentos, luego intente:

    ```bash
    cd src
    OPENAI_API_KEY=sk-... OPENAI_ORG=org-... python openai.py --config ${YOUR_DIR}/config.yaml 
    ```

4. Postprocese sus resultados en `${YOUR_DIR}` de la siguiente manera:

    ```bash
    DIR=... # e.g., gpt-3.5-turbo/general/
    DATA=... # e.g., inspired
    OPENAI_API_KEY=sk-...
    OPENAI_ORG=org-...

    OPENAI_API_KEY=${OPENAI_API_KEY} OPENAI_ORG=${OPENAI_ORG} python tools/post_fix.py \
        --from_json ${YOUR_DIR}/${DATA}_test.jsonl \
        --prompt_config ${YOUR_DIR}/${DATA}_config.yaml

    # if this extraction is not special
    cp gpt-3.5-turbo/general/extract.py ${YOUR_DIR}
    python ${YOUR_DIR}/extract.py --dataset ${DATA}

    python tools/evaluate.py \
        --from_json ${YOUR_DIR}/intermediate/${DATA}/extracted.jsonl
    ```

#### Para LLMs Locales (`BAIZE-V2` y `Vicuna`)

1. Instale las dependencias relacionadas

    ```bash
    pip install transformers
    pip install jsonargparse
    pip install tqdm
    pip install fschat
    ```

2. Creamos el archivo `${YOUR_DIR}/config.yaml` similar al archivo de configuración de OpenAI, por ejemplo:

    ```bash
    cat src/baize/general/inspired_config.yaml
    ```

    ```yaml
    from_json: ../data/inspired/test.jsonl
    to_json: baize/general/inspired_test.json
    pretrained_model_name_or_path: ../../llms/baize_13b/models--project-baize--baize-v2-13b/snapshots/983e06d987a05584de7d251e8177945dc98600cf
    temperature: 0.0 
    max_tokens: 512 
    n_print: 100 
    prompt: "Pretend you are a movie recommender system. \n I will give you a conversation between a user and you (a recommender system). Based on the conversation, you reply me with 20 recommendations without extra sentences.\n Here is the conversation: {}"
    ```

3. Ejecutamos el modelo de manera similar y luego postprocesamos los resultados de la misma manera, donde podemos dejar `OPENAI_API_KEY` y `OPENAI_ORG` en blanco.

    ```bash
    cd src
    python localmodels.py --config ${YOUR_DIR}/config.yaml 
    ```

### ¿Más Resultados Generados?

Para más resultados de modelos como UniCRS y otros baselines, estamos organizando nuestros resultados y desarrollando un kit de herramientas (toolkit) para sistemas de recomendación conversacional que permita construir esos modelos de manera conveniente. ¡Queden atentos!

## Resumen de Recursos

Compartimos los recursos creados en este proyecto:

| Tipo | Enlace | Nota |
| ---- | ---- | ---- |
| Código | [This repo]() | Scripts y resultados de LLMs. |
| Datos | [Reddit-Movie-raw]() | Los datos sin procesar de conversaciones relacionadas con recomendación de películas en Reddit. | 
| Datos | [Reddit-Movie-small-V1]() | Versión de un año (2022) de los datos CRS de Reddit-Movie, con procesamiento V1. |
| Datos | [Reddit-Movie-large-V1]() | Versión de diez años (2012-2022) de los datos CRS de Reddit-Movie, con procesamiento V1. |
| Datos | [ChatGPT Annotations]()  | Anotaciones de ChatGPT para NER de películas. **[¡PRÓXIMAMENTE!]** |
| Modelo | [Move-Extractor-T5]() | Modelo T5 ajustado (fine-tuned) con anotaciones de ChatGPT para extraer nombres de películas del texto sin procesar. **[¡PRÓXIMAMENTE!]** |
| Código | [Reddit Processing]() | Scripts en Python para procesar texto sin procesar de Reddit a datos CRS. **[¡PRÓXIMAMENTE!]** |

## Citación

Por favor, cite nuestro artículo si utiliza nuestros recursos compartidos. ¡Gracias!

```
@inproceedings{he23large,
  title = Large language models as zero-shot conversational recommenders",
  author = "Zhankui He and Zhouhang Xie and Rahul Jha and Harald Steck and Dawen Liang and Yesu Feng and Bodhisattwa Majumder and Nathan Kallus and Julian McAuley",
  year = "2023",
  booktitle = "CIKM"
}
```

Y nuestro conjunto de datos original de Reddit proviene de [pushshift.io](https://pushshift.io), por lo que también cítelo:

```
@inproceedings{baumgartner2020pushshift,
  title={The pushshift reddit dataset},
  author={Baumgartner, Jason and Zannettou, Savvas and Keegan, Brian and Squire, Megan and Blackburn, Jeremy},
  booktitle={Proceedings of the international AAAI conference on web and social media},
  volume={14},
  pages={830--839},
  year={2020}
}
```

## Información de Contacto

Por favor, contacte a [Zhankui He](https://aaronheee.github.io) si tiene alguna pregunta o sugerencia. ¡Gracias!
