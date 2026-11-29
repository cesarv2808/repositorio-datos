# Dataset: `freMTPL2freq` (French Motor Third-Party Liability)

## Descripción General
El conjunto de datos **`freMTPL2freq`** contiene información de **678,013 pólizas de seguro automotriz** (responsabilidad civil contra terceros) en Francia, observadas mayoritariamente durante un período de un año. 

Es un dataset estándar en ciencia actuarial, estadística y Machine Learning utilizado para **modelar y predecir la frecuencia de siniestros** (cantidad de accidentes reportados) según las características del conductor, del vehículo y de la zona geográfica.

* **Filas:** 678,013 pólizas únicas.
* **Columnas:** 12 variables (1 identificador, 1 variable objetivo, 1 variable de exposición y 9 características de riesgo).
* **Valores faltantes (`NaN`):** 0 (el dataset viene limpio de nulos).

---

## Diccionario de Variables

| Columna | Tipo | Descripción |
| :--- | :--- | :--- |
| **`IDpol`** | Numérica (Int) | Identificador único de la póliza (sirve para cruzar datos con la tabla de costos `freMTPL2sev`). |
| **`ClaimNb`** | Numérica (Int) | **Variable objetivo:** Número de siniestros (reclamos) registrados durante el período de cobertura. |
| **`Exposure`** | Numérica (Float) | Tiempo de exposición al riesgo expresado en años (ej. `0.5` equivale a 6 meses asegurado). |
| **`Area`** | Categórica | Código de la zona geográfica donde reside el conductor (clasificado de la `'A'` a la `'F'`, de menor a mayor urbanización). |
| **`VehPower`** | Numérica (Int) | Potencia del vehículo (escala ordinal; valores más altos indican mayor potencia). |
| **`VehAge`** | Numérica (Int) | Antigüedad del vehículo en años. |
| **`DrivAge`** | Numérica (Int) | Edad del conductor principal en años (mínimo 18 años en Francia). |
| **`BonusMalus`** | Numérica (Int) | Índice de historial de siniestralidad (entre `50` y `350`). `< 100` indica bonificación (buen historial) y `> 100` penalización. |
| **`VehBrand`** | Categórica | Marca del vehículo (anonimizada en categorías como `'B1'`, `'B2'`, etc.). |
| **`VehGas`** | Categórica | Tipo de combustible del vehículo (`Diesel` o `Regular`). |
| **`Density`** | Numérica (Int) | Densidad poblacional (habitantes por $\text{km}^2$) de la ciudad donde vive el conductor. |
| **`Region`** | Categórica | Región administrativa de Francia donde se emitió la póliza. |

---

## Notas Importantes para el Modelado
1. **Variable `Exposure` (Exposición):** No debe tratarse como una característica predictora común. En modelos de frecuencia de siniestros (como regresiones de Poisson o redes neuronales), se utiliza como *offset* (peso de tiempo) para calcular la tasa real de siniestros por año (`ClaimNb / Exposure`).
2. **Desbalanceo:** La gran mayoría de las pólizas tienen `ClaimNb = 0` (sin accidentes), lo cual es normal en datos de seguros.
3. **Dataset complementario:** Este archivo suele acompañarse de `freMTPL2sev`, que contiene el monto monetario (`ClaimAmount`) de cada siniestro vinculado mediante `IDpol`.

## Fuente
* **Paquete original:** `CASdatasets` (Computational Actuarial Science with R) / Disponible también en [OpenML](https://www.openml.org/d/41214) y [Kaggle](https://www.kaggle.com/datasets/floser/french-motor-claims-datasets-fremtpl2freq).
