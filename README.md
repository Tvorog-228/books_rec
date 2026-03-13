# 📚 Non-Fiction Recommender

Motor de recomendación personal para lectores que prefieren la realidad a la ficción.

## 📜 El Origen
Ante la falta de datasets puros de **No Ficción**, creé un pipeline de dos etapas:
1. **Scraper:** Extracción de títulos y autores desde listas de **Goodreads**.
2. **Enricher:** Uso de la **API de Google Books** para obtener descripciones y géneros.
3. **Dataset:** Una base curada de **+4,100 libros** listos para procesar.

## 🧠 Lógica Técnica
El sistema utiliza un enfoque de **Filtrado Basado en Contenido**:
* **TF-IDF:** Convierte las descripciones en vectores numéricos, priorizando términos clave sobre palabras comunes.
* **K-Nearest Neighbors (KNN):** Encuentra los libros más cercanos en el espacio vectorial mediante **Similitud del Coseno**.
* **Eficiencia:** Implementado para funcionar con baja RAM sin necesidad de matrices de similitud densas.

## 🛠️ Stack
* **Python** (Pandas, Scikit-Learn)
* **Google Books API**
