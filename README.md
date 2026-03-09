# 🔧 End-to-End Data Pipeline | Analytics Engineer Portfolio

Pipeline de datos end-to-end que consume datos de una API pública, aplica Medallion Architecture (Bronze/Silver/Gold) y expone los resultados en Power BI. Implementado en dos plataformas: Microsoft Fabric y Databricks.

---

## 🛠️ Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-0078D4?style=flat&logo=microsoft&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-003366?style=flat&logo=apachespark&logoColor=white)

---

## 🏗️ Arquitectura
```
API Pública (Open-Meteo)
    ↓
Python (requests + pandas)  ← Ingesta
    ↓
Bronze Layer                ← Datos crudos
    ↓
Silver Layer                ← Limpieza y tipado
    ↓
Gold Layer                  ← Agregaciones y lógica de negocio
    ↓
dbt                         ← Transformaciones, tests y documentación
    ↓
Power BI / Fabric Report    ← Visualización
```

---

## 📁 Estructura del proyecto
```
/ingestion       → Scripts Python de consumo de API
/dbt             → Modelos, tests y documentación dbt
/fabric-version  → Implementación en Microsoft Fabric
/databricks-version → Implementación en Databricks
```

---

## ✅ Status

- [ ] Ingesta desde API con Python
- [ ] Medallion Architecture (Bronze / Silver / Gold)
- [ ] Modelos dbt + tests
- [ ] Dashboard en Power BI
- [ ] Versión Fabric
- [ ] Versión Databricks

---

## 👤 Autor

**Pablo Barrionuevo**  
[LinkedIn](https://www.linkedin.com/in/pablobarrionuevo/) · [GitHub](https://github.com/PabloNBarrionuevo)
