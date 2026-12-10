# Predicción de Fuga de clientes (Churn)

## Contexto de negocio:

El objetivo es predecir la fuga de clientes (churn) de manera anticipada en una empresa de telecomunicaciones,
de modo que la compañia disminuya perdidas implementando estrategias para asegurar la permanencia
de posibles churners.

### Tasa de churn

|  |  |
| :---: | :---: |
| ![Tasa churn contrato](reports/tasa_churn_contrato.png) | ![Tasa churn online security](reports/tasa_churn_onlisecurity.png) |

Como puede observarse,la tasa de churn aumenta a menor duracion del contrato con la compañia,otro factor
importante es la seguridad en linea que presenta una tasa de abandono del **40%** entre clientes que con cuentan con ella.

### Cargos mensuales de acuerdo al estatus de churn

![Grafica](reports/tcargos_mensuales.png)

Ademan un analisis estadistico arrojo que los clientes que han echo churn,presentan en mediana cargos mensuales 
mas elevados que los clientes que se han quedado.

## Conjunto de datos:

El conjunto de datos cuenta con 7043 registros ,con un desbalance de clases de
**73.4%** contra un **26.5%** ,de los cuales se hizo una division estratificada
del **80%** para entrenamiento(N=5634)/ **20%** de prueba(N=1408)

## Metricas de evaluacion:

Se priorizo como metrica objetivo a f1 logrando asi un equilibrio entre Recall y precision
evitando posibles perdidas de dinero al reducir la cantidad de falsos positivos.

| XGBoost |LinearRegression |
| :---: | :---: |
| ![Matriz de Confusion XGBoost](reports/matriz_conf_xgb.png) | ![Matriz de ConfucionLogisticRegression](reports/matriz_cong_reglog.png) |

## Evaluacion de Modelos

|            |   LogisticRegression |   XGBoost |
|:-----------|-------------------:|----------:|
| roc_auc_cv |           0.6195   |  0.6268   |
| roc_auc    |           0.840861 |  0.847516 |
| Precision  |           0.512821 |  0.538324 |
| Recall     |           0.802139 |  0.807487 |
| f1         |           0.625652 |  0.645989 |

## Feature Importance

![Importancia de variables XGB](reports/feature_importance_xgb.png)

# Insigths

* Campañas de retención focalizadas con bajo desperdicio: El modelo identifica al 80.7 % de los clientes que van a cancelar con una precisión del 53.8 %. Esto permite dirigir incentivos de retención (descuentos o mejoras de plan) exclusivamente al grupo marcado por XGBoost, reduciendo el costo de subsidiar a clientes que no pensaban irse.
* Migración incentivada de contratos mensuales: Dado que el tipo de contrato es el principal detonante de fuga y las tarifas mensuales altas aceleran el abandono, ofrecer un descuento del 10–15 % durante los primeros 3 meses a clientes con contrato mes a mes y facturación alta a cambio de migrar a un plan anual.
* Paquetes de seguridad en línea: Ante el 40 % de tasa de abandono en usuarios sin OnlineSecurity, incluir este servicio sin costo adicional durante 6 meses para clientes nuevos con contratos mensuales, aumentando el costo de cambio  antes de que cumplan su primer año.