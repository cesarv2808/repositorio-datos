# Proposito de Repositorio
Este repositorio tiene el fin de almacenar bases de datos crudas para ser utilizadas en proyectos de machine learning, data science, visualización o cualquier iniciativa en la que necesites emplear estos datos.

## Catálogo de Conjuntos de Datos

| Dataset | Carpeta | Dominio / Tema | Formato | Fuente Original |
| :--- | :--- | :--- | :--- | :--- |
| **BankSim** (Detección de fraude) | [`/BankSim`](./BankSim) | Finanzas / Fraude | `.zip` / `.csv` | [Kaggle (ealaxi)](https://www.kaggle.com/datasets/ealaxi/banksim1?utm_source=chatgpt.com&select=bs140513_032310.csv) |
| **freMTPL2freq** (Modelado de frecuencia de siniestros) | [`/freMTPL2freq`](./freMTPL2freq) | Seguros / Frecuencia | `.csv` / `.rda` | [GitHub](https://github.com/dutangc/CASdatasets/tree/master/data)|

## Cómo usar estos datos en Python

Puedes cargar cualquiera de los archivos directamente en un DataFrame de `pandas` sin necesidad de descargarlos manualmente a tu equipo, utilizando el enlace **Raw** del archivo correspondiente:

```python
import pandas as pd

url = "https://githubusercontent.com"
df = pd.read_csv(url, compression="zip")
df.head()
```

---

## ⚖️ Créditos y Licencias

Los conjuntos de datos alojados en este repositorio pertenecen a sus respectivos autores e instituciones originales y se distribuyen aquí **únicamente con fines educativos, académicos y de reproducibilidad**. 

Antes de utilizar cualquier dataset en proyectos externos o comerciales, revisa los términos de su licencia original detallados dentro del `README.md` de cada carpeta.
