La demo utilizza un ambiente Conda customizzato.
Per la preparazione dell'ambiente, sono partito dalla ambiente TF2.6 vers. 2 ed ho installato catboost e MLFLOW.

L'ambiente è poi stato pubblicato con l'Object Storage, in modo da poterlo poi usare da un altro NB (ok) e dal Model Deployment.
La slug è tf26_catboostv1_0

Open Source: la demo, per scelta, utilizza una combinazione bilanciata di soluzioni Oracle ed Open Source.

ad esempi, per l'ottimizzazione degli hyper-parametri ho scelto di usare direttamente Optuna. Avrei potuto usare ADSTuner.

Ho usato MLFlow per il tracking.
