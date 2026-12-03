# Dashboard de siniestralidad

> **Proyecto de demostración. Todos los datos son ficticios y generados artificialmente; cualquier parecido con la realidad es coincidencia.**

## Problema
Una aseguradora ficticia ("Aseguradora Andina Demo") quiere saber en qué ramos y regionales pierde dinero por reclamaciones.

## Solución
Se generan 5.000 pólizas y 1.500 siniestros sintéticos (semilla 42), se calculan las medidas de siniestralidad, frecuencia y severidad, y se arma un tablero con semáforo (verde <55 %, amarillo 55–70 %, rojo >70 %) y tres hallazgos.

## Herramientas
Python (pandas, numpy, faker, matplotlib) · medidas DAX para Power BI / Looker Studio.

## Cómo reproducirlo
```bash
pip install pandas numpy faker matplotlib
python src/generar_datos.py   # crea data/polizas.csv y data/siniestros.csv
python src/dashboard.py       # crea docs/dashboard_siniestralidad.png
```
Para construirlo en **Power BI**: importa los dos CSV, relaciona `polizas[poliza_id]` con `siniestros[poliza_id]` (uno a muchos), crea una tabla de fechas y usa las medidas de [`docs/medidas_dax.md`](docs/medidas_dax.md).

## Resultados
Siniestralidad global: **55,5 %** (rango creíble 45–70 %). Ramo más desfavorable: Salud (64 %). Regional más desfavorable: Cali (60 %).

![dashboard](docs/dashboard_siniestralidad.png)

## Aprendizajes
Modelar una relación uno a muchos, definir medidas reutilizables y traducir umbrales de negocio a un semáforo.

*Nota:* la versión de este repo es un tablero estático en Python; el `.pbix` o el enlace de Looker Studio se agregan cuando lo montes con los CSV.
