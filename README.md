# Análisis Predictivo de Diabetes — Grupo 4
## MCDI500 · Programación para Ciencia de Datos

Implementación de un flujo reproducible de ciencia de datos aplicado
al análisis predictivo de diabetes sobre el Pima Indians Diabetes Database.

**Integrantes:**
- Daniel Hormazábal
- Cristian Pasten
- Enso Guidotti

**Docente:** Omar Salinas Silva

---

## Dataset

- **Nombre:** Pima Indians Diabetes Database
- **Fuente:** UCI Machine Learning Repository / Kaggle
- **Registros:** 768 · **Variables:** 8 predictoras + 1 objetivo (Outcome)
- **Ubicación:** `data/raw/diabetes.csv`

---

## Estructura del repositorio

| Carpeta / Archivo | Contenido |
|---|---|
| `data/raw/` | Dataset original sin modificar |
| `data/processed/` | Dataset preprocesado (generado en F2) |
| `notebooks/` | Notebooks Jupyter por fase (F1–F4) |
| `docs/` | Informes técnicos por fase |
| `requirements.txt` | Dependencias con versiones fijas |
| `.gitignore` | Archivos excluidos del repositorio |

---

## Reproducción del entorno

```bash
git clone 
cd proyecto-grupo4-mcdi500
python -m venv venv
source venv/bin/activate       # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```