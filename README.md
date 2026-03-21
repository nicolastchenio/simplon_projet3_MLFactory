# 1) Lancer l’infrastructure #

Le projet utilise Docker Compose pour démarrer les services nécessaires :

MLflow server

MinIO (stockage des artefacts)

Lancer l’infrastructure :
```
docker-compose up -d --build
```

L’option :

-d lance les conteneurs en arrière-plan

--build reconstruit les images si nécessaire

sites accessible sur :
- mlflow => http://localhost:5000
- minio => http://localhost:9000
- api => http://localhost:8000
- front => http://localhost:8501


# Les scripts sont exécutés avec uv run #

Entrainer un modèle RandomForest
```
uv run python src/train/train.py --model randomforest
```
Entrainer un modèle Logistic Regression
```
uv run python src/train/train.py --model logistic
```
Entrainer et mettre en production
```
uv run python src/train/train.py --model randomforest --production
```
ou

```
uv run python src/train/train.py --model logistic --production
```

Dans ce cas :
- le modèle est enregistré dans MLflow
- l’alias production est assigné à la dernière version

# 2) le test #

1) Entrainer un modèle Logistic Regression en production
```
uv run python src/train/train.py --model logistic --production
```

2) lancer une prdiction sur streamlit en (http://localhost:8501/)
3) aller sur mlflow (http://localhost:5000/)
   - iris_experiment est present
   - en allant sur http://localhost:5000/#/experiments/1/models on accede a notre modele
   - si on le selectionne on vois alias "production"

4) Entrainer un modèle randomforest Regression en production
```
uv run python src/train/train.py --model randomforest --production
```
   -c est le modele version2 qui est utilisé pour faire la prediction
5) aller sur mlflow (http://localhost:5000/)
   - notre nouveau modele (version2) est present et il est en production (notre modele version n'est plus en production)
6) Entrainer un simple modèle Logistic Regression
```
uv run python src/train/train.py --model logistic
```
7) aller sur mlflow (http://localhost:5000/)
   - notre nouveau modele (version3) est present mais il n est pas en production car on a entrainer auparavant un simple modèle logistic qui n'etait pas en production => c est toujours le modele version 2 qui est en production
    - sur http://localhost:5000/#/models/iris_model on peut voir tout les modele avec les alias

8) lancer une prdiction sur streamlit en (http://localhost:8501/)
   - c est toujours le modele version 2 qi fait la prediction

9) aller sur mlflow (http://localhost:5000/#/models/iris_model)
    -modifier les alias en mettant "production" pour le modele version 3 et en supprimer alias ""production" au moele version 2

10) lancer une prdiction sur streamlit en (http://localhost:8501/)
11) c'est MAINTENANT le modele version 3 qui fait la prediction