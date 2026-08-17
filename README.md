# Procesamiento de Texto y Semántica Distribuida: El Principito

Repositorio oficial para el desarrollo del proyecto de procesamiento de lenguaje natural (PLN), enfocado en la transición desde representaciones tradicionales (como One-Hot Encoding) hacia **Representaciones Distribuidas (Word Embeddings)** utilizando redes neuronales con **Word2Vec** y **Gensim**.

---

## 🛠️ Contenido del Repositorio

El repositorio cumple con los requerimientos solicitados para la entrega:

1. **Notebook del Proyecto (`.ipynb`):** Contiene el flujo completo de:
   - Carga de datos.
   - Limpieza y lematización del texto utilizando **SpaCy**.
   - Vectorización y entrenamiento del modelo con **Word2Vec**.
2. **Archivos de Texto (`.txt`):**
   - `requirements.txt`: Dependencias necesarias para ejecutar el proyecto.
   - `texto_procesado.txt`: Resultado del texto limpio tras el procesamiento.
3. **Visualizaciones Gráficas (`.png`):**
   - `espacio_vectorial_heatmap.png`: Mapa de calor de los embeddings.
   - `espacio_vectorial_pca.png`: Proyección bidimensional (PCA) del espacio semántico.

---

## ⚙️ Requisitos e Instalación

Para instalar las dependencias necesarias de forma local o en Google Colab, ejecuta el archivo de requerimientos:

```bash
pip install -r requirements.txt
python -m spacy download es_core_news_sm
