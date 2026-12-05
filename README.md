# Dashboard Analítico de Inflación y Precios en Medicamentos y Productos de Bienestar 2026

Proyecto final de **Administración de Proyectos de TI** · Licenciatura en Ciencia de Datos · ESCOM-IPN · Grupo 7AV1

Dashboard interactivo (Streamlit) para explorar el archivo estático de precios de medicinas y productos
de bienestar de 2026: filtros por categoría y rango de precios, indicadores clave (KPI) y gráficos de
barras, dispersión, líneas y distribución.

## Alcance
- Herramienta **descriptiva e informativa**.
- Se alimenta únicamente del archivo estático de 2026 (sin datos en tiempo real).
- Sin autenticación de usuarios ni modelos predictivos.

## Equipo
Estrada Gómez Mariel Alejandra · Lugo Avalos Vanessa Aidee · Solis Luna Luis Carlos

## Ejecución local
```bash
pip install -r requirements.txt
streamlit run app.py
```
Coloca el archivo de datos (`.csv` o `.xlsx`) en la carpeta `data/`. La app detecta las columnas de precio,
categoría, producto y fecha; si alguna no se reconoce, se puede elegir en *Filtros → Configuración de columnas*.

## Despliegue en Streamlit Community Cloud
1. Sube este repositorio a GitHub (incluyendo la carpeta `data/` con el archivo).
2. Entra a <https://share.streamlit.io> e inicia sesión con GitHub.
3. *Create app* → elige el repositorio, la rama `main` y el archivo principal `app.py` → *Deploy*.

## Estructura
```
app.py              # aplicación Streamlit
requirements.txt    # dependencias
data/               # archivo estático de precios 2026
.streamlit/         # tema de la aplicación
```
